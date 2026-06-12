# Research: sources/linux/drivers/clk/sunxi-ng/ccu-sun55i-a523.c

## Purpose
This file implements the main CCU driver for the Allwinner A523. It defines the SoC’s PLL topology, derived fixed-factor outputs, bus roots, peripheral and multimedia clocks, reset lines, and probe-time PLL initialization required to expose the A523 clock tree through the generic sunxi CCU framework.

## Important APIs/Data Structures
- `osc24M[]` is the root parent-data array bound to the DT `hosc` input.
- Multiple `struct ccu_nm` and `struct ccu_nkmp` objects model the A523 PLLs, while helper arrays like `pll_periph0_4x_hws[]` allow reuse of intermediate PLL outputs as parents.
- The file makes heavy use of fixed-factor helpers to expose practical outputs such as `pll-periph0-600M`, `pll-periph1-300M`, and `pll-videoX-3x`.
- `sun55i_a523_ccu_clks[]`, `sun55i_a523_hw_clks`, `sun55i_a523_ccu_resets[]`, and `sun55i_a523_ccu_desc` are the registration/export backbone.
- `pll_regs[]` identifies all PLL registers requiring probe-time enable/LDO/lock sanitization.

## Control Flow
- The file first defines the main PLL graph and derived outputs, then system/peripheral clocks, then exported hardware-clock and reset tables.
- `sun55i_a523_ccu_probe()` maps MMIO, iterates over all PLL registers to set enable, LDO-enable, and lock-enable bits that the generic clock code does not model directly, then forces `m1 = 0` and `m0 = 0` for PLL_AUDIO0.
- Probe registers the clock/reset provider through `devm_sunxi_ccu_probe()`.
- A standard platform driver binds to `"allwinner,sun55i-a523-ccu"`.

## Dependencies
- Uses Linux clock/provider, IO, module, and platform-device infrastructure.
- Includes A523 dt-binding headers directly and also depends on `../clk.h` plus the full sunxi-ng helper stack (`ccu_common.h`, `ccu_reset.h`, `ccu_div.h`, `ccu_gate.h`, `ccu_mp.h`, `ccu_mult.h`, `ccu_nk.h`, `ccu_nkm.h`, `ccu_nkmp.h`, `ccu_nm.h`).
- Serves as a provider for sibling A523 R_CCU and MCU CCU drivers, which reference several of its exported parent names.

## Integration Points
- Provides the primary A523 clock/reset provider to DT consumers across CPU, interconnect, USB, display, camera, video, audio, NPU, and peripheral subsystems.
- Supplies named parent clocks consumed by `ccu-sun55i-a523-r.c` and `ccu-sun55i-a523-mcu.c`.
- Registers through the shared sunxi CCU namespace with `MODULE_IMPORT_NS("SUNXI_CCU")`.

## Risks
- The driver explicitly compensates for hardware bits not representable in the generic PLL model; if future framework changes or silicon variants alter those assumptions, probe-time writes may become incorrect.
- The file is especially dense with derived outputs and helper parent arrays, increasing maintenance risk around naming consistency and parent selection.
- PLL_AUDIO0 is intentionally constrained to default divider settings, which simplifies exact-rate support but narrows flexibility.
- Because sibling A523 CCU drivers depend on exact exported parent names, renaming or removing intermediate outputs would create cross-file breakage.

## Test/Build Signals
- Build-time signals include successful compilation against both dt-bindings and `../clk.h`, plus correct linkage with the sunxi CCU helper library.
- Runtime registration hinges on `devm_platform_ioremap_resource()` and `devm_sunxi_ccu_probe()` succeeding after PLL bit sanitization.
- System-level testing should verify cross-provider parent resolution, especially for the A523 R_CCU and MCU CCU drivers that consume names exported here.
- `module_platform_driver` and the OF match for `"allwinner,sun55i-a523-ccu"` define the main integration hook for deployment.
