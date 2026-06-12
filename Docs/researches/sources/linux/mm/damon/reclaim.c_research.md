# Research: sources/linux/mm/damon/reclaim.c

## Purpose
This file implements the `damon_reclaim` module, a module-parameter driven DAMON user that reclaims cold physical memory by installing a `DAMOS_PAGEOUT` scheme over system RAM.

## Important APIs/Data Structures
- Module parameters control enablement, input commits, minimum cold age, quotas, watermarks, monitoring attributes, monitor region, address unit, anonymous-page skipping, stats, and kdamond PID reporting.
- `damon_reclaim_new_scheme()` creates a cold-region `struct damos` that pages out regions with zero accesses for at least `min_age`.
- `damon_reclaim_apply_parameters()` builds a temporary physical-address DAMON context, validates inputs, adds quota goals and filters, chooses a system RAM range, then commits it into the global `ctx`.
- `damon_reclaim_turn()` starts or stops the DAMON worker.
- `damon_reclaim_damon_call_fn()` periodically copies scheme stats and handles `commit_inputs`.

## Control Flow
At module init, the code creates a physical-address context and target with `damon_modules_new_paddr_ctx_target()`. If `enabled` was set on the kernel command line, it starts monitoring. Enabling later through the `enabled` parameter calls `damon_reclaim_turn(true)`, which applies current parameters, starts DAMON, and installs a repeated `damon_call()` callback. While running, setting `commit_inputs` causes the callback to rebuild and commit the parameter context. Disabling calls `damon_stop()`.

## Dependencies
The file depends on DAMON core/module helper APIs, kernel parameter parsing, module infrastructure, and `modules-common.h` macros for exposing quota, watermark, monitoring attribute, and stats parameters. It requires physical-address DAMON ops and system RAM range selection support.

## Integration Points
It integrates with `paddr.c` through `DAMON_OPS_PADDR`, with DAMOS through `DAMOS_PAGEOUT`, quota goals, watermarks, and filters, and with userspace through `/sys/module/damon_reclaim/parameters/*` or module parameters. The read-only `kdamond_pid` parameter exposes the worker thread PID while active.

## Risks
Invalid `aggr_interval` or zero `addr_unit` would break age conversion or address conversion; the code rejects those cases. Parameter changes are not live unless `commit_inputs` is written, so users can observe stale runtime behavior. If `skip_anon` is set, only an anonymous-page filter is added; other reclaim eligibility still depends on physical folio state and DAMOS filters. Failed parameter commit while running returns an error to the DAMON call path and may disable operation depending on caller behavior.

## Test/Build Signals
Build coverage comes from the `damon_reclaim` module and `modules-common.h` parameter macros. Runtime signals include `enabled` reflecting DAMON running state, `kdamond_pid` changing from `-1`, and stats parameters such as tried/applied regions and quota exceeds increasing. Core DAMOS quota/filter behavior is covered by DAMON KUnit tests in the listed core test header.
