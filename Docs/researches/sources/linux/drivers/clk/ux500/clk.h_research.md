# Research: sources/linux/drivers/clk/ux500/clk.h

## Purpose
This header is the internal constructor API for the Ux500 clock subsystem. It gives top-level setup code one place to access PRCC, PRCMU, and AB8500 sysctrl clock builders.

## Important APIs/Data Structures
- Declares PRCC constructors: `clk_reg_prcc_pclk()` and `clk_reg_prcc_kclk()`.
- Declares PRCMU constructors for gate, scalable, rate-only, OPP-managed, voltage-managed, and `clkout` clocks.
- Declares AB8500 sysctrl constructors for gates, fixed-rate gates, and parent-selecting clocks.

## Control Flow
- There is no executable logic here.
- Board or DT init files include this header and pick the constructor matching the required hardware behavior.

## Dependencies
- Depends on forward declarations of `struct clk`, `struct clk_hw`, `struct device`, and kernel scalar types like `resource_size_t` and `u8/u16/u32`.

## Integration Points
- Used by `u8500_of_clk.c` for bulk PRCMU and PRCC registration.
- Used by `abx500-clk.c` for PMIC-side clock registration.

## Risks
- The header exposes many subtly different constructors; callers must choose the policy variant that matches firmware and power requirements.
- Because it is internal-only, there is little type-level guidance about which clocks need OPP or parent-rate propagation semantics.

## Test/Build Signals
- Build success requires all declared functions to be defined in the corresponding source files linked from the Ux500 Makefile.
- No direct tests exist here.
