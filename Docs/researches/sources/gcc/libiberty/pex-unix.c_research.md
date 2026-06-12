# Research: sources/gcc/libiberty/pex-unix.c

## Purpose
This file provides the generic Unix-family backend for the `pex` subsystem, including UWIN and VMS cases. It handles descriptor setup, child creation, waiting, optional timing capture, pipe creation, and cleanup for the common pipeline engine.

## Important APIs/data structures
- `funcs` exports the Unix `pex_funcs` implementation.
- `pex_init` delegates to `pex_init_common`.
- `pex_unix_open_read`, `pex_unix_open_write`, `pex_unix_close`, `pex_unix_pipe`, `pex_unix_fdopenr`, and `pex_unix_fdopenw` adapt Unix file and pipe operations.
- `pex_unix_exec_child` has three implementation families: spawn-based, `posix_spawn`-based, and `vfork`/`exec`-based.
- `pex_wait` and `pex_unix_wait` manage child collection and optional `struct pex_time` capture; `status_list` backs the fallback path when only plain `wait` is available.

## Control flow
At runtime the file chooses an execution strategy at compile time. The spawn and `posix_spawn` variants build descriptor remapping explicitly, then launch and close inherited descriptors. The `vfork` path sets up an error-reporting pipe, remaps stdin/stdout/stderr, optionally swaps `environ`, executes `execv`/`execvp`, and reports child-side setup failures back to the parent. Waiting routes through `wait4`, `waitpid`, or a manual `wait` loop with status caching depending on host capabilities. If `pex_free` is cleaning up forgotten children, `pex_unix_wait` sends `SIGTERM` before waiting.

## Dependencies
It depends on `pex-common.h`, `libiberty.h`, `environ.h`, Unix process APIs (`open`, `close`, `pipe`, `dup2`, `exec*`, `wait*`, `kill`), optional `spawn*`, optional `posix_spawn*`, optional `getrusage`, and host configuration macros from `config.h`.

## Integration points
This backend is the primary provider for `pex-common.c` on Unix-like targets. It also exposes compatibility with VMS long-pointer argument conversion through `to_ptr32`.

## Risks
Descriptor bookkeeping is intricate and heavily feature-conditional. The `vfork` path temporarily mutates `environ`, which is safe only under the intended parent/child scheduling semantics. Cleanup-time `SIGTERM` can be surprising if callers expect `pex_free` to be passive. The fallback status-cache path uses `obj->sysdep` as a linked list, so backend/private state ownership must remain consistent.

## Test/build signals
There is no dedicated self-test, but the file contains several maintenance signals: compile-time selection across `wait4`/`waitpid`/`wait`, multiple child-launch strategies, and explicit `FD_CLOEXEC` handling. Successful builds on a target depend on the configure probes matching the host’s actual process API semantics.
