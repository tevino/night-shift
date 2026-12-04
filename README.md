# Night Shift

Run non-urgent tasks when your GPU is free.

Designed for `pi` users who hosts local models on Mac.

## Dependencies

- macOS 14+
- a working [pi](https://pi.dev) installation

## Install

```sh
brew install tevino/tap/night-shift
```

The background server starts automatically (managed by `brew services`).
After upgrading, restart it so it runs the new binary:

```sh
brew services restart night-shift
```

## Typical workflow

```mermaid
flowchart TB
  A[ Add task ] ---> Q
    Q[ Wait for completion ] --> R{ Review result }
    R -->|not yet| F[ Follow up ]
    F -->Q
  R ---->|done| D[ Delete ]
```


### Add task
```sh
# in any project directory
ns add "find 3 low-effort, high-impact improvements for this project"

# wait until ns complete the task when the GPU is free, or you can:
ns start-now
```

### Review task results
```sh
# check if tasks are completed
ns
# review task results interactively and follow up with more instructions
ns review
```


**For your first run**: since `ns` runs the agent who might access arbitrary files and folders, you will be asked for permission to allow `ns` to access some folders, but actually it's the agent that's accessing. Commands like `find /` might trigger many sensitive folders, for example.


## Privacy

There's no server, all data is saved locally on your device.
