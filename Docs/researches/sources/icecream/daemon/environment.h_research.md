# Research: sources/icecream/daemon/environment.h

## Purpose
This header declares the daemon’s environment-management API. It defines the interface used by other daemon units to create, install, clean, verify, and enter compiler environments.

## Important APIs/Data Structures
The declared functions cover cache cleanup (`cleanup_cache`), native environment creation (`start_create_env`, `finish_create_env`), enumeration (`available_environments`), streamed installation (`start_install_environment`, `finalize_install_environment`), cleanup/removal (`remove_environment_files`, `remove_native_environment_files`), environment entry (`chdir_to_environment`), and verification (`verify_env`). It depends on `Environments` and `FileChunkMsg` from `comm.h`.

## Control Flow
There is no executable logic in the header itself. It describes a split-phase API for both native environment creation and remote installation, signaling that callers are expected to manage child pipes, size accounting, and finalization explicitly.

## Dependencies
The file includes `comm.h`, `<list>`, `<string>`, and `<unistd.h>`, and forward-declares `MsgChannel`. Its declarations assume callers have access to Unix uid/gid types and the Icecream messaging layer.

## Integration Points
This header is the contract between daemon control logic and the environment-management implementation in `environment.cpp`. The presence of `MsgChannel*`, `FileChunkMsg*&`, and uid/gid parameters shows that environment handling is intertwined with both protocol I/O and privilege management.

## Risks
The API surface is broad and fairly low-level, especially around pipe file descriptors and mutable `FileChunkMsg*&` handoff. That gives callers flexibility, but it also means misuse can lead to leaked descriptors, incomplete installs, or incorrect privilege transitions.

## Test/Build Signals
There are no direct tests embedded here. The strongest structural signal is the deliberate split between start/finalize functions, which implies asynchronous or staged execution in the daemon and should be covered by integration tests rather than unit-only checks.
