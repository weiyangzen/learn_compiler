# Research: sources/linux/mm/damon/modules-common.h

## Purpose

`modules-common.h` defines shared module-parameter macros and paddr setup declarations for DAMON modules. It keeps reclaim, LRU sort, and stat module parameter naming consistent.

## Important APIs/Data Structures

- `DEFINE_DAMON_MODULES_MON_ATTRS_PARAMS(attrs)` exposes sample, aggregation, and region-count parameters from a `struct damon_attrs`.
- `DEFINE_DAMON_MODULES_DAMOS_TIME_QUOTA(quota)` exposes time quota and reset interval.
- `DEFINE_DAMON_MODULES_DAMOS_QUOTAS(quota)` extends time quota parameters with size quota.
- `DEFINE_DAMON_MODULES_WMARKS_PARAMS(wmarks)` exposes watermark interval and high/mid/low thresholds.
- `DEFINE_DAMON_MODULES_DAMOS_STATS_PARAMS(stat, ...)` exposes read-only tried/applied/quota-exceeded stats counters.
- `damon_modules_new_paddr_ctx_target()` is declared for shared paddr context creation.

## Control Flow

The macros expand at file scope into `module_param_named()` declarations that bind module parameters directly to fields of existing DAMON attribute, quota, watermark, or stats structures. Runtime interpretation is left to each module, which reads these fields when enabling or committing inputs.

## Dependencies

The header depends on `linux/moduleparam.h` and DAMON structure layouts from users that include `linux/damon.h`. The setup function declaration is implemented in `modules-common.c`.

## Integration Points

`lru_sort.c` uses these macros for monitoring attributes, quotas, watermarks, and stats. Other DAMON modules can use the same macros so their module parameters remain aligned in naming and permissions.

## Risks

The macros expose structure fields directly, so modules must validate values before applying them to running contexts. Parameter permissions are fixed by the macros: mutable settings use `0600`, while stats use `0400`. Field renames in DAMON structs require updating the macros and all consumers together.

## Test/Build Signals

Build signals include successful macro expansion in each module that includes the header. Runtime signals include creation of expected module parameters with correct names, permissions, and values, plus successful validation and commit of parameter changes by consuming modules.
