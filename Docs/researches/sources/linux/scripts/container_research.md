# Research: sources/linux/scripts/container

## Purpose
This Python command runs a kernel build or arbitrary command inside a container image while mounting the current source tree at `/src`. It abstracts Docker and Podman differences and preserves host user identity.

## Important APIs/Data Structures
`ContainerRuntime` is the abstract base with `run()`, `_do_run()`, and `_do_abort()`. `CommonRuntime` builds shared `run` options. `DockerRuntime` adds `--user uid:gid`; `PodmanRuntime` adds `--userns keep-id`. `Runtimes` discovers and selects runtime classes. `_get_logger()` configures structured logging.

## Control Flow
Argument parsing collects image, command, runtime, UID/GID, env file, shell mode, and verbosity. `main()` selects an explicit runtime or the first present runtime, constructs the runtime object, and calls `run()`. A unique container name is generated; on `KeyboardInterrupt`, the container is killed and exit status 1 is returned.

## Dependencies
It uses Python `abc`, `argparse`, `logging`, `os`, `pathlib`, `shutil`, `subprocess`, `sys`, and `uuid`. It shells out to `podman` or `docker`.

## Integration Points
This is documented by the kernel container build workflow and can be called from the kernel tree root to build or test in reproducible images. `--env-file` and `--shell` support interactive developer use.

## Risks
The current working directory is mounted wholesale into the container, so container commands can modify the source tree. UID/GID arguments are strings from argparse and passed directly to runtime options. Docker and Podman identity semantics differ, and the script assumes either runtime supports the selected flags.

## Test/Build Signals
Expected signals are a runtime debug log in verbose mode, correct `/src` working directory inside the container, and matching exit status from the container command. Tests should cover runtime selection failures, explicit Docker/Podman choice, env-file propagation, shell TTY mode, and interrupt cleanup.
