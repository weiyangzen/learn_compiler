# Research: sources/linux/mm/damon/sysfs.c

## Purpose
This file implements the top-level DAMON sysfs interface under `/sys/kernel/mm/damon/admin`. It lets users create kdamond instances, contexts, monitoring attributes, targets, initial regions, and schemes, then control DAMON execution through sysfs commands.

## Important APIs/Data Structures
- Kobject-backed containers model the hierarchy: UI directory, `kdamonds`, `kdamond`, `contexts`, `context`, `targets`, `target`, `regions`, `region`, monitoring `attrs`, `intervals`, and `intervals_goal`.
- `enum damon_sysfs_cmd` defines state commands: `on`, `off`, `commit`, quota-goal commit, stats update, tried-bytes/regions update, tried-region clear, effective-quota update, and tuned-interval update.
- `damon_sysfs_apply_inputs()` converts one sysfs context into a `struct damon_ctx`.
- `damon_sysfs_turn_damon_on()` builds and starts DAMON, then installs a repeated refresh callback.
- `state_store()` parses user commands and dispatches to `damon_sysfs_handle_cmd()`.

## Control Flow
`subsys_initcall()` creates `/sys/kernel/mm/damon/admin/kdamonds`. Users write counts such as `nr_kdamonds`, `nr_contexts`, `nr_targets`, and `nr_regions` to create numbered directories. A context selects an operation mode (`vaddr`, `fvaddr`, or `paddr`), address unit, attributes, targets, and schemes. Writing `on` to a kdamond `state` file builds a DAMON context from the sysfs tree, starts DAMON, and schedules repeated refresh work if `refresh_ms` is nonzero. Other `state` commands either stop DAMON, commit changed inputs through `damon_call()`, update stats/quotas/intervals, or walk schemes to populate tried-region directories.

## Dependencies
The file depends on kobject/sysfs infrastructure, PID lookup, scheduler task structures, slab allocation, DAMON core APIs, and shared scheme functions from `sysfs-common.h`. It also includes `tests/sysfs-kunit.h` for conditional KUnit coverage.

## Integration Points
It is the primary userspace integration for DAMON control. It calls `damon_select_ops()` to bind contexts to operation backends registered by `paddr.c` and `vaddr.c`. It calls `damon_sysfs_add_schemes()` and related helpers from `sysfs-schemes.c` for DAMOS scheme conversion and runtime reporting.

## Risks
Only one context per kdamond is currently supported, even though the hierarchy has a contexts layer. Many mutations use `mutex_trylock()` and return `-EBUSY`, so userspace must retry. Running kdamonds block directory resizing. PID targets require live PIDs when contexts are built. Input validation is split between store handlers and final context conversion, so malformed ranges can persist in sysfs until `on` or `commit` fails.

## Test/Build Signals
Build signals include successful DAMON sysfs initialization and available operation names appearing only for registered ops. Runtime signals include `state` reflecting `on`/`off`, `pid` showing the kdamond PID, and stats or tried-region commands updating scheme files. `CONFIG_DAMON_SYSFS_KUNIT_TEST` includes a target-addition test for sysfs conversion.
