# Research: sources/linux/include/linux/sh_clk.h

## Purpose
`sh_clk.h` defines the legacy SuperH clock framework data structures, operations, helper macros, and registration functions for module-stop clocks, divider clocks, reparentable clocks, and frequency-table based rate handling.

## Important APIs/data structures
- `struct clk_mapping` tracks a physical register mapping, virtual base, length, and reference count.
- `struct sh_clk_ops` defines clock operations: optional legacy init, enable/disable, recalc, set rate, set parent, and round rate.
- `struct clk` is the core clock object with parent/children lists, parent table fields, operation pointers, use count, rate, flags, enable/status registers, divider masks, private data, mapping, and optional CPU frequency table.
- Flags describe enable-on-init, register access width, and masking divider state on disable.
- Helper functions include root clock recalculation, propagation, reparenting, register/unregister, init-clock enabling, rate-table build/round/find, and divider/multiplier range rounding.
- Macros such as `SH_CLK_MSTP*`, `SH_CLK_DIV4`, `SH_CLK_DIV6`, `SH_CLK_DIV6_EXT`, and `SH_CLK_FSIDIV` initialize common clock definitions.

## Control flow
Platform clock tables are initialized with macros and registered through functions such as `clk_register()`, `sh_clk_mstp_register()`, `sh_clk_div4_register()`, or `sh_clk_div6_register()`. Enable and rate-change requests dispatch through `sh_clk_ops`, update `struct clk` state, and propagate rate changes through child lists. Reparentable divider clocks use parent tables and source field metadata to switch parents.

## Dependencies
The header includes list, seq-file, CPU frequency, type, kref, common clock, and error helpers. It references `struct cpufreq_frequency_table` and uses MMIO pointers for register-backed clocks.

## Integration points
This header integrates SuperH clock definitions with platform clock registration, CPU frequency tables, and device clock lookup entries via `CLKDEV_CON_ID`, `CLKDEV_DEV_ID`, and `CLKDEV_ICK_ID`. It is a legacy SH-specific layer rather than the generic common clock framework API alone.

## Risks
Register access width flags must match hardware or enable/disable writes can corrupt adjacent fields. Parent table metadata and source shifts must match the register layout. `usecount`, tree propagation, and mapping references require consistent lifecycle handling. The deprecated `sh_clk_mstp32_register()` hides older assumptions about 32-bit access.

## Test/build signals
Build signals include SH platform clock tables and `CONFIG_SH_CLK_CPG_LEGACY`. Runtime validation should cover clock registration, enable/disable register writes at each access width, rate recalculation and propagation, divider rounding, parent switching, CPU frequency table generation, and unregister cleanup.
