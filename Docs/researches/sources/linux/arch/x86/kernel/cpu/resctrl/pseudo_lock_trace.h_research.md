# Research: sources/linux/arch/x86/kernel/cpu/resctrl/pseudo_lock_trace.h

## Purpose
This header defines tracepoints used by resctrl pseudo-locking code to report measured latency and cache residency outcomes.

## Important APIs/data structures
- Trace events:
  - `pseudo_lock_mem_latency(latency)`
  - `pseudo_lock_l2(l2_hits, l2_miss)`
  - `pseudo_lock_l3(l3_hits, l3_miss)`
- Standard trace header boilerplate:
  - `TRACE_SYSTEM resctrl`
  - `TRACE_INCLUDE_PATH .`
  - `TRACE_INCLUDE_FILE pseudo_lock_trace`

## Control flow
No direct control flow. When `CREATE_TRACE_POINTS` is defined in `pseudo_lock.c`, `define_trace.h` materializes the tracepoint implementation. Runtime producers call the generated `trace_pseudo_lock_*()` helpers.

## Dependencies
- Kernel tracepoint infrastructure.
- Include path arrangement from the local resctrl Makefile.

## Integration points
- `pseudo_lock.c` emits these events during latency and residency measurement flows.
- User-space tracing tools can subscribe to these tracepoints for pseudo-lock analysis.

## Risks
- Trace header include mechanics are fragile; wrong include path settings break generation.
- Event schema changes affect tracing consumers.
- The header is intentionally local-directory-sensitive, hence the Kbuild `-I$(src)` workaround.

## Test/build signals
- Build-time trace generation is the main signal.
- Runtime validation comes from seeing `resctrl` trace events with expected fields during pseudo-lock measurement activity.
