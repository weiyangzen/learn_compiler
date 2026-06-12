# Research: sources/linux/arch/mips/bcm63xx/clk.c

## Purpose
Implements the BCM63xx clock framework glue, including per-block enable/disable sequencing, rate handling, and clkdev lookup-table registration.

## Important APIs/Data Structures
- Key functions: `clk_enable_unlocked()`, `clk_disable_unlocked()`, `bcm_hwclock_set()`, `enet_misc_set()`, `enetx_set()`, `ephy_set()`, `swpkt_sar_set()`, `swpkt_usb_set()`, `enetsw_set()`, `pcm_set()`
- Data structures/types: `struct clk`, `struct clk_lookup`
- Notable macros/constants: `HSSPI_PLL_HZ_6328`, `HSSPI_PLL_HZ_6362`
- Exported symbols: `clk_enable`, `clk_disable`, `clk_get_parent`, `clk_set_parent`, `clk_get_rate`, `clk_set_rate`, `clk_round_rate`

## Control Flow
Peripheral-specific helpers manipulate performance and reset registers for Ethernet, USB, SPI, PCIE, XTM, and related blocks. Public `clk_enable()`, `clk_disable()`, and rate/parent helpers serialize updates with a mutex. `bcm63xx_clk_init()` chooses the lookup table that matches the detected CPU and registers it with clkdev.

## Dependencies
- Headers: `<linux/init.h>`, `<linux/export.h>`, `<linux/mutex.h>`, `<linux/err.h>`, `<linux/clk.h>`, `<linux/clkdev.h>`, `<linux/delay.h>`, `<bcm63xx_cpu.h>`, `<bcm63xx_io.h>`, `<bcm63xx_regs.h>`, `<bcm63xx_reset.h>`
- Representative call dependencies: `clk_enable_unlocked()` -> `set()`; `clk_disable_unlocked()` -> `set()`; `bcm_hwclock_set()` -> `bcm_perf_readl()`, `bcm_perf_writel()`; `enet_misc_set()` -> `BCMCPU_IS_6338()`, `BCMCPU_IS_6345()`, `BCMCPU_IS_6348()`, `bcm_hwclock_set()`

## Integration Points
Exports clock APIs used by BCM63xx platform devices and ties platform-specific clock control into the generic Linux clk consumer model.

## Risks
- The main risk is tight coupling to board or SoC-specific assumptions with limited self-validation in the file itself.

## Test/Build Signals
- Boot signal: this file participates in init sequencing via `arch_initcall(bcm63xx_clk_init)`.
