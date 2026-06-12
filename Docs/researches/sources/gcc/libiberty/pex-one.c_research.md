# Research: sources/gcc/libiberty/pex-one.c

## Purpose
This file provides a convenience wrapper for running exactly one subprocess through the `pex` API and retrieving its status in one call. It is the simplest bridge between callers and the more general pipeline machinery.

## Important APIs/data structures
- `pex_one` is the only exported routine in this file.
- Internally it uses `struct pex_obj *`, `pex_init`, `pex_run`, `pex_get_status`, and `pex_free`.

## Control flow
`pex_one` allocates a fresh `pex_obj` with `pex_init`, runs the child with `pex_run`, and, if launch succeeded, calls `pex_get_status` for a single status slot. If status retrieval fails, it synthesizes the error message `"pex_get_status failed"` and sets `*err` to zero. It always calls `pex_free` before returning the final error string or `NULL`.

## Dependencies
It depends on `config.h`, `libiberty.h`, and the public `pex_*` API implemented by `pex-common.c` plus the active platform backend.

## Integration points
This is an adapter layer above the full `pex` subsystem. It is useful for call sites that do not need multi-stage pipelines, temporary I/O management, or direct access to `pex_obj`.

## Risks
The wrapper intentionally hides most of the richer `pex` state, so callers cannot inspect output pipes, timing data, or intermediate child state. It hardcodes `pex_init (0, ...)`, leaving global backend defaults rather than enabling extra features itself. Error reporting is lossy when `pex_get_status` fails because it replaces any backend detail with a generic string.

## Test/build signals
There is no in-file test logic. The small size and direct delegation mean most validation comes from the underlying `pex` implementation, so regressions here are more likely to be API-contract regressions than algorithmic ones.
