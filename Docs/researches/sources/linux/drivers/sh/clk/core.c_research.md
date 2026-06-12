# Research: sources/linux/drivers/sh/clk/core.c

## Purpose
Implements the legacy SuperH clock framework: clock registration, enable/disable reference counting, rate propagation, parent switching, rate rounding helpers, syscore resume restore, and late boot disabling of unused clocks.

## Important APIs/Data Structures
Important globals are `clock_list`, `root_clks`, `clock_lock`, `clock_list_sem`, and `allow_disable`. Exported APIs include `clk_register`, `clk_unregister`, `clk_enable`, `clk_disable`, `clk_get_rate`, `clk_set_rate`, `clk_set_parent`, `clk_get_parent`, and `clk_round_rate`. Helper APIs include `clk_rate_table_build`, `clk_rate_table_find`, `clk_rate_table_round`, `clk_rate_div_range_round`, `clk_rate_mult_range_round`, `clk_reparent`, `propagate_rate`, and `recalculate_root_clocks`.

## Control Flow
Clock registration establishes an MMIO mapping, links the clock under its parent or root list, then adds it to the global list. Enable recursively enables parents before the child and increments usecounts under `clock_lock`; disable decrements usecounts and disables child then parent only when the count reaches zero. Rate changes call clock ops, recalculate the target, and propagate recalculated rates to descendants. Parent changes are allowed only while the clock usecount is zero. PM resume reapplies parent/rate settings for enabled clocks, and `late_initcall` disables unused clocks before allowing future hardware disable operations.

## Dependencies
Depends on legacy `<linux/sh_clk.h>` clock structures, MMIO mapping, krefs, list locking, syscore ops, cpufreq frequency-table helpers, and optional PM.

## Integration Points
Used by `cpg.c` helper registrations and platform clock definitions. Exports GPL symbols for legacy SH clock users. The syscore hook integrates clock restore with suspend/resume, while `late_initcall` changes boot-time disable semantics.

## Risks
Usecount, parent recursion, and mapping refcounts must remain balanced. Parent switching while enabled is rejected, so callers must handle `-EBUSY`. The framework disables all zero-use clocks at late init, which can expose missing initial `clk_enable` calls. Rate table rounding assumes valid frequency tables and parent rates.

## Test/Build Signals
Build under legacy SH clock configurations. Runtime tests should register root/child clocks, enable/disable nested users, verify late-init disable behavior, set rates and parents, run suspend/resume with enabled clocks, and validate mapping teardown on unregister.
