# Research: sources/gcc/libiberty/pex-djgpp.c

## Purpose
This file supplies the DJGPP backend for the shared `pex` subsystem. It adapts the generic `pex-common.c` pipeline logic to a DOS extender environment with no pipe support and with synchronous `spawn*`-based child execution.

## Important APIs/data structures
- `funcs` exports the DJGPP implementation of the `pex_funcs` hook table.
- `pex_init` disables `PEX_USE_PIPES` before calling `pex_init_common`.
- `pex_djgpp_open_read`, `pex_djgpp_open_write`, and `pex_djgpp_close` wrap DOS-style `open`/`close`.
- `pex_djgpp_exec_child` redirects stdio around a `spawnv`, `spawnvp`, `spawnve`, or `spawnvpe` call.
- `pex_djgpp_wait` returns cached exit statuses from `obj->sysdep`.

## Control flow
Because DJGPP cannot stream pipeline stages through pipes, `pex_init` clears that capability and the common layer falls back to temp files. `pex_djgpp_exec_child` duplicates original standard descriptors, `dup2`s requested input/output/error descriptors into place, invokes a synchronous spawn variant with `P_WAIT`, restores the original descriptors, and stores the resulting status in an integer array attached to `obj->sysdep`. `pex_djgpp_wait` later reports the saved status rather than waiting on a live process.

## Dependencies
It depends on `pex-common.h`, `process.h`, `fcntl.h`, `unistd.h`, `sys/stat.h`, standard errno handling, and DJGPP’s text/binary open flags.

## Integration points
This backend plugs into `pex-common.c` through the `pex_funcs` table. It is used indirectly by `pex_run`, `pex_one`, and `pexecute` when libiberty is built for DJGPP.

## Risks
Execution is effectively synchronous even though the higher-level API models child handles. That means semantics differ from Unix/Win32 backends. Error handling during descriptor save/restore is repetitive and brittle. Pipe support is absent, so any caller assumption about streaming I/O must degrade to temp files. The status array lives in `sysdep` without a cleanup hook, so memory reclamation relies on the generic object lifetime.

## Test/build signals
There is no in-file self-test. Build-time capability is explicit: `pex_init` forcibly masks out `PEX_USE_PIPES`, and the `funcs` table leaves `pipe`, `fdopenr`, `fdopenw`, and `cleanup` as `NULL`, signaling the intended reduced feature set.
