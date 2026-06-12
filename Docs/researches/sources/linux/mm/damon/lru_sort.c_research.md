# Research: sources/linux/mm/damon/lru_sort.c

## Purpose

`lru_sort.c` implements the DAMON_LRU_SORT module. It monitors physical memory with DAMON and applies two DAMOS schemes: prioritize hot regions on LRU lists and deprioritize cold regions so reclaim can find them earlier.

## Important APIs/Data Structures

- Module parameters control enablement, live commits, active-memory target ratio, interval autotuning, young-page filtering, hot/cold thresholds, quotas, watermarks, monitoring attributes, monitor region, address unit, stats, and read-only kdamond PID.
- Global runtime state is `ctx` and `target`, created as a DAMON physical-address context and target.
- `damon_lru_sort_new_hot_scheme()` creates a `DAMOS_LRU_PRIO` scheme; `damon_lru_sort_new_cold_scheme()` creates a `DAMOS_LRU_DEPRIO` scheme.
- `damon_lru_sort_apply_parameters()` builds a temporary parameter context, validates and converts inputs, creates schemes, applies filters and quota goals, sets the target region, then commits to the live context.
- A repeating `damon_call_control` updates exported stats and handles `commit_inputs`.

## Control Flow

Initialization verifies DAMON core readiness, creates the physical-address context/target, stores the call-control data pointer, and starts sorting immediately if the `enabled` parameter was set earlier. Enabling at runtime applies parameters, starts DAMON in exclusive mode, and installs the repeating DAMON call. Disabling stops the DAMON context.

Parameter application creates a fresh paddr context to validate a complete configuration before committing. It computes the hot access threshold from `hot_thres_access_freq` and current aggregation settings, computes cold age in aggregation intervals, creates hot and cold schemes with half the total time quota each, adds active/inactive memory quota goals when requested, optionally adds young-page filters, sets the requested or default biggest System RAM region, and commits the result into `ctx`.

While running, the repeating callback copies hot/cold scheme stats to module parameters and, when `commit_inputs` is set, reapplies all parameters except `enabled`. Invalid committed parameters disable the module through the error path.

## Dependencies

The module depends on `CONFIG_DAMON_LRU_SORT`, `DAMON_PADDR`, DAMON core APIs, `modules-common.h`, module parameter infrastructure, and paddr DAMOS actions for LRU priority/depriority. It also relies on DAMON quota goals, watermarks, filters, and default System RAM range selection implemented in `core.c`.

## Integration Points

Users configure and observe the module through `damon_lru_sort.*` module parameters. The module participates as an exclusive DAMON context, so it can conflict with other exclusive DAMON users. It uses `damon_commit_ctx()` for live parameter replacement and `damon_call()` to update stats from the worker thread safely.

## Risks

The module uses a single global context, so enable/disable and parameter commits must remain serialized by module parameter handling and DAMON internals. Invalid live inputs can disable the module. `addr_unit` must not be zero and changes the meaning of physical-address parameters. Active/inactive quota goals can make hot and cold schemes compete if configured too aggressively. Exclusive DAMON start can fail if another exclusive context is running.

## Test/Build Signals

Build signals include `CONFIG_DAMON_LRU_SORT=y` with `CONFIG_DAMON_PADDR`. Runtime signals include `damon_lru_sort.enabled`, a nonnegative `kdamond_pid` while running, changing hot/cold stats parameters, successful `commit_inputs` reset to false after a commit, watermark-driven activation/deactivation, and expected LRU priority/depriority DAMOS stats under synthetic hot and cold memory workloads.
