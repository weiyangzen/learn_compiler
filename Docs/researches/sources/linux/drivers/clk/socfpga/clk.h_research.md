# Research: sources/linux/drivers/clk/socfpga/clk.h

## Purpose
Defines shared constants, prototypes, and per-clock wrapper structures for the older SoCFPGA clock drivers.

## Important APIs/Data Structures
- Register offset macros such as `CLKMGR_CTRL`, `CLKMGR_BYPASS`, `CLKMGR_L4SRC`, and `CLKMGR_PERPLL_SRC`.
- Utility macros like `streq()`, `SYSMGR_SDMMC_CTRL_SET()`, and `SYSMGR_SDMMC_CTRL_SET_AS10()`.
- Global MMIO bases `clk_mgr_base_addr` and `clk_mgr_a10_base_addr`.
- Initializer prototypes for standard and Arria10 clock blocks.
- `struct socfpga_pll`, `struct socfpga_gate_clk`, and `struct socfpga_periph_clk`, which extend `struct clk_gate` with divider, bypass, and system-manager metadata.

## Control Flow
This is a declaration-only header. Runtime control flow lives in the implementation files that consume these structures. The header’s main role is to standardize how gate/peripheral/PLL clock objects carry register offsets, bypass state, fixed divisors, and optional regmap-backed system-manager access.

## Dependencies
- Depends on `<linux/clk-provider.h>` for `struct clk_gate` and common clock framework types.
- Gate clock definitions also depend on regmap support through the `sys_mgr_base_addr` field.

## Integration Points
- Shared by multiple SoCFPGA driver implementations.
- Connects clock-manager code to system-manager SDMMC tuning configuration via the SDMMC helper macros.

## Risks
- Shared headers set the contract for multiple source files; changing field semantics here can break several implementations at once.
- Raw exported globals for clock-manager base addresses make initialization order important and increase coupling.

## Test/Build Signals
- Build signal: inclusion boundary for legacy SoCFPGA clock sources.
- No executable logic or tests are present; correctness is inferred from successful compilation and matching field use in implementation files.
