# Research: sources/linux/drivers/clk/ux500/clk-sysctrl.c

## Purpose
This file provides common clock framework wrappers for AB8500 sysctrl-backed clocks: simple gates, fixed-rate gates, and parent-selecting clocks.

## Important APIs/Data Structures
- `struct clk_sysctrl` stores the device handle, up to four parent-specific register selectors/masks/bits, fixed rate, enable delay, and current parent index.
- `clk_sysctrl_prepare()/unprepare()` use `ab8500_sysctrl_write()` and `ab8500_sysctrl_clear()` to gate clocks.
- `clk_sysctrl_set_parent()/get_parent()` manage parent mux state across multiple sysctrl registers.
- Public constructors are `clk_reg_sysctrl_gate()`, `clk_reg_sysctrl_gate_fixed_rate()`, and `clk_reg_sysctrl_set_parent()`.

## Control Flow
- `clk_reg_sysctrl()` validates arguments, allocates state with devm, copies register programming arrays, creates `clk_init_data`, and calls `devm_clk_register()`.
- Gate prepare writes the primary control bit and optionally sleeps for the configured stabilization delay.
- Parent changes clear the old parent bit first, then write the new one, and attempt rollback if the new write fails.

## Dependencies
- Depends on AB8500 sysctrl accessors, common clock framework registration, and `struct device` lifetime management.

## Integration Points
- `abx500-clk.c` is the primary user and builds PMIC clocks on top of these helpers.
- Any AB8500-backed clock consumer receives these clocks through the one-cell provider installed by the PMIC clock driver.

## Risks
- The implementation assumes only one active parent selection bit at a time and does not verify hardware state before changing it.
- Parent index starts at `0` regardless of firmware state, so software may not mirror bootloader configuration until a change occurs.
- Provider installation and most constructor call sites do not aggressively propagate all failures.

## Test/Build Signals
- Build signal is successful compilation against AB8500 sysctrl headers.
- Runtime signal is correct gating and parent selection of PMIC clocks, especially when enable delays are required.
