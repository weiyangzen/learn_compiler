# Research: sources/gcc/libiberty/pexecute.c

## Purpose
This file preserves the legacy `pexecute`/`pwait` API on top of the newer `pex_*` subsystem. It exists as a compatibility shim for older callers while explicitly steering new code toward `pex_init`/`pex_run`/`pex_get_status`/`pex_free`.

## Important APIs/data structures
- `pexecute` starts or extends a single global execution chain.
- `pwait` retrieves a status from that chain and frees it once the final status has been consumed.
- Static globals `pex` and `idx` hold the in-progress `pex_obj` and the count of launched programs.

## Control flow
When called with `PEXEXECUTE_FIRST`, `pexecute` creates a fresh global `pex_obj` with `PEX_USE_PIPES` enabled and resets `idx`. Subsequent calls reuse that object until the chain is finished. Each launch delegates to `pex_run`, translating legacy flags into `PEX_LAST` and `PEX_SEARCH`. Instead of returning a real PID, `pexecute` returns a one-based index. `pwait` converts that index back to zero-based form, fetches statuses via `pex_get_status`, and frees the global `pex_obj` after the caller retrieves the last status.

## Dependencies
It depends on `config.h`, `libiberty.h`, standard `free`, and the public `pex_*` API.

## Integration points
This is strictly a compatibility layer between old libiberty consumers and the newer `pex` machinery. It assumes only one active chain at a time across the process.

## Risks
The global static state makes the API non-reentrant and unsafe for concurrent independent users. The shim also changes semantics relative to real process IDs by returning a one-based ordinal. The comment notes that the original implementation did not require ordered status retrieval, but this wrapper effectively does because it frees the entire chain after the last expected `pwait`.

## Test/build signals
There is no in-file test harness. The strongest signal is the file comment labeling `pexecute` as old and directing new code away from it, which implies maintenance priority is compatibility rather than evolution.
