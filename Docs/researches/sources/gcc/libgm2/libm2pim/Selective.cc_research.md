# Research: sources/gcc/libgm2/libm2pim/Selective.cc

## Purpose
This file exposes `select(2)`, `timeval`, `fd_set`, and raw single-byte file-descriptor I/O to the Modula-2 `Selective` module. It is a portability wrapper that turns C structs and macros into exported C-callable entry points with stable gm2 naming.

## Important APIs/Data Structures
The main exported APIs are `Select`, `InitTime`, `GetTime`, `SetTime`, `KillTime`, `InitSet`, `KillSet`, `FdZero`, `FdSet`, `FdClr`, `FdIsSet`, `GetTimeOfDay`, `MaxFdsPlusOne`, `WriteCharRaw`, and `ReadCharRaw`. The key data structures are `struct timeval` and `FDSET_T`, where `FDSET_T` is `fd_set` if `HAVE_SELECT` is available and a placeholder `void` type otherwise. Module registration occurs through `m2pim_M2RTS_RegisterModule`.

## Control Flow
When `HAVE_STRUCT_TIMEVAL` is enabled, the wrapper allocates `timeval` and `fd_set` objects on demand, mutates them through the exported setters, and passes them directly into `select`/`gettimeofday`. `Select` is a thin call-through to libc. `MaxFdsPlusOne` computes the `nfds` argument expected by `select`. The raw byte helpers directly call `write` and `read` on the passed file descriptor. On platforms without `struct timeval`, the file compiles a fallback API surface that returns `NULL`, `0`, or `-1` instead of performing real work.

## Dependencies
The implementation depends on `config.h`, `m2rts.h`, and platform headers such as `<sys/time.h>`, `<sys/types.h>`, and `<unistd.h>`. It also relies on libc allocation routines when `HAVE_STDLIB_H` is present and on the system's `select` family when the relevant feature macros are enabled.

## Integration Points
The file integrates with gm2 by exporting names under the `m2pim_Selective_*` and `m2pim_M2_Selective_*` conventions and registering itself during constructor execution. Modula-2 code can treat C-managed `timeval` and `fd_set` allocations as opaque handles and use this layer to drive readiness polling and unbuffered descriptor I/O.

## Risks
`InitTime` and `InitSet` do not check for allocation failure before writing through the returned pointer. `WriteCharRaw` and `ReadCharRaw` ignore short I/O and error returns, which can mis-handle pipes, sockets, terminals, or interrupted syscalls. The fallback branch preserves the symbol interface but silently disables behavior, so unsupported platforms may fail at runtime in non-obvious ways. There is also a minor code-quality issue in the `InitSet` fallback branch, where the surrounding source suggests it has received less exercise than the main path.

## Test/Build Signals
The file's build signal is successful compilation under the platform feature macros that gate `select`, `timeval`, and allocation support. Runtime validation would need to confirm that allocated `timeval`/`fd_set` objects survive round-trips through the exported getters/setters and that `Select` plus raw byte I/O behave correctly on actual descriptors. No dedicated tests are defined in the file itself; module registration is the only explicit integration hook.
