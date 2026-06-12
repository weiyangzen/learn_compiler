# Research: sources/linux/drivers/clk/spear/spear3xx_clock.c

## Purpose
This file builds the legacy common clock tree for SPEAr3xx machines and then layers machine-specific additions for SPEAr300, SPEAr310, or SPEAr320. It wires raw MMIO clock control registers into Linux clock objects and binds those clocks to device names with `clk_register_clkdev()`.

## Important APIs/Data Structures
`pll_rate_tbl`, `aux_rate_tbl`, and `gpt_rate_tbl` provide rate programming tables for PLL, auxiliary synthesizer, and GPT helper clocks. The file relies heavily on the SPEAr-specific helpers from `<linux/clk/spear.h>` such as `clk_register_vco_pll()`, `clk_register_aux()`, and `clk_register_gpt()`, plus generic common clock APIs like `clk_register_gate()`, `clk_register_mux()`, `clk_register_divider()`, and `clk_register_fixed_factor()`. A single static spinlock `_lock` serializes register access for all clock mutations.

## Control Flow
`spear3xx_clk_init()` is the main entry point. It creates root oscillators, fixed PLL3 and watchdog clocks, then programs PLL1/PLL2 VCO-backed clocks, AHB/APB buses, synthesizers, gates, muxes, and RAS-exported clocks. After the common tree exists, it selects one machine-specific extension with `of_machine_is_compatible()`: `spear300_clk_init()`, `spear310_clk_init()`, or `spear320_clk_init()`. Those helpers only register additional fixed-factor or mux clocks relevant to that derivative, with SPEAr320 additionally forcing some UART parents to `ras_apb_clk`.

## Dependencies
The file depends on the common clock framework, the SPEAr helper clock implementations, device-tree machine compatibility checks, and the caller providing `misc_base` and sometimes `soc_config_base` MMIO mappings. It assumes the register layout encoded in the local `#define` offsets and bit fields matches the active SoC.

## Integration Points
Integration is mostly through `clk_register_clkdev()` aliases such as `"d0000000.serial"`, `"fc400000.dma"`, `"e0800000.eth"`, and the RAS clock names consumed by machine-specific clocks. The machine-specific code on SPEAr320 also integrates with board configuration registers under `soc_config_base`, not just the main misc clock block.

## Risks
There is almost no error handling after clock registration calls, so failed registrations can silently leave a partial tree behind. Device lookup strings are board-specific and fragile; if a peripheral name changes, the clock link breaks. The machine split is runtime-only, so a bad compatibility string can register the wrong peripheral set. SPEAr320 explicitly overrides UART parents, which is correct for that platform but easy to regress if the parent ordering changes.

## Test/Build Signals
Build-time signals are mostly compile guards `CONFIG_MACH_SPEAR300`, `CONFIG_MACH_SPEAR310`, and `CONFIG_MACH_SPEAR320`, which prune the derivative helpers. Runtime validation comes from successful early boot clock registration and from peripherals resolving their `clkdev` aliases; there are no local self-tests or probe-time sanity checks in this file.
