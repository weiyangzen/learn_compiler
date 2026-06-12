# Research: sources/linux/drivers/cxl/core/suspend.c

## Purpose
`suspend.c` is a tiny shared state file that tracks whether any CXL memory device is currently active. The counter is used as a global guard for suspend/resume-sensitive logic elsewhere in the CXL stack.

## Important APIs/Data Structures
- Single state variable: `static atomic_t mem_active`
- APIs:
  - `bool cxl_mem_active(void)`
  - `void cxl_mem_active_inc(void)`
  - `void cxl_mem_active_dec(void)`

## Control Flow
- `cxl_mem_active_inc()` increments the global atomic counter.
- `cxl_mem_active_dec()` decrements it.
- `cxl_mem_active()` returns whether the count is non-zero.
- There is no extra policy, bounds checking, or lifecycle logic in this file; it is a pure shared counter module.

## Dependencies
- Linux atomic operations and CXL memdev header declarations.

## Integration Points
- Exported increment/decrement helpers are available to other CXL modules under the `CXL` namespace.
- Consumers elsewhere decide when memdev activity should block suspend-like transitions.

## Risks
- The API is intentionally minimal, so correctness depends entirely on balanced external calls; underflow/imbalance would not be caught here.
- Because this is global process-wide state, one misbehaving caller affects all CXL suspend decisions.

## Test/Build Signals
- Very small compile surface with two exported symbols.
- Validation is mostly indirect: balanced caller behavior and expected suspend gating in higher-level tests.
