# Research: sources/gcc/libiberty/pex-common.h

## Purpose
This header defines the shared internal contract for libiberty’s process-execution subsystem. It centralizes descriptor constants, the persistent `pex_obj` state layout, and the `pex_funcs` virtual table that lets `pex-common.c` drive Unix, Win32, DJGPP, and MSDOS backends through one interface.

## Important APIs/data structures
- `struct pex_obj` stores pipeline flags, program name, temp-file base, pending input source, stderr pipe, child arrays, cached statuses/times, deferred cleanup file list, backend function table, and backend-private `sysdep`.
- `struct pex_funcs` defines backend hooks for `open_read`, `open_write`, `exec_child`, `close`, `wait`, `pipe`, `fdopenr`, `fdopenw`, and optional `cleanup`.
- Constants `STDIN_FILE_NO`, `STDOUT_FILE_NO`, `STDERR_FILE_NO`, `READ_PORT`, and `WRITE_PORT` normalize descriptor conventions across backends.
- `pex_init_common` is declared as the shared constructor used by backend-specific `pex_init` functions.

## Control flow
The header itself contains no executable logic, but it defines the call graph shape: client code obtains a backend-specific `pex_obj`; `pex-common.c` uses the fields in `pex_obj` to move a pipeline forward; backend hooks are invoked through `pex_funcs` for all OS-sensitive operations; and the object caches state across multiple pipeline stages until `pex_free`.

## Dependencies
It includes `config.h`, `libiberty.h`, `stdio.h`, and sometimes `sys/types.h` to ensure `pid_t` is available. The header also relies on `struct pex_time` being visible via libiberty declarations.

## Integration points
Every `pex-*` backend includes this header and populates a `const struct pex_funcs funcs`. `pex-common.c` is its primary consumer. Higher-level compatibility APIs such as `pex_one` and `pexecute` depend on the public `pex_*` functions built on this internal layout.

## Risks
This is a fragile ABI boundary inside libiberty: field order, semantic meaning, and hook signatures must stay aligned across all backends and `pex-common.c`. The `sysdep` void pointer pushes correctness obligations onto each backend and makes mismatches compile-clean but fail at runtime.

## Test/build signals
There are no tests in the header, but it is saturated with portability cues: conditional `pid_t` inclusion, explicit descriptor constants, and comments describing ownership and lifecycle rules for backend hooks. Those comments are effectively part of the build contract.
