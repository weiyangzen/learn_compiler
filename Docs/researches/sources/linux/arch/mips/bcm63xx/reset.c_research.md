# Research: sources/linux/arch/mips/bcm63xx/reset.c

## Purpose
Implements BCM63xx core reset-bit handling used by peripheral clock/reset sequencing.

## Important APIs/Data Structures
- Key functions: `bcm63xx_reset_bits_init()`, `__bcm63xx_core_set_reset()`, `bcm63xx_core_set_reset()`
- Data structures/types: `enum bcm63xx_core_reset`
- Notable macros/constants: `__GEN_RESET_BITS_TABLE`, `BCM3368_RESET_SPI`, `BCM3368_RESET_ENET`, `BCM3368_RESET_USBH`, `BCM3368_RESET_USBD`, `BCM3368_RESET_DSL`, `BCM3368_RESET_SAR`, `BCM3368_RESET_EPHY`, `BCM3368_RESET_ENETSW`, `BCM3368_RESET_PCM`
- Exported symbols: `bcm63xx_core_set_reset`

## Control Flow
`bcm63xx_reset_bits_init()` runs as a `postcore_initcall()` to select the SoC-specific reset-bit table. `__bcm63xx_core_set_reset()` and exported `bcm63xx_core_set_reset()` then assert or deassert reset lines for named cores.

## Dependencies
- Headers: `<linux/init.h>`, `<linux/export.h>`, `<linux/mutex.h>`, `<linux/err.h>`, `<linux/clk.h>`, `<linux/delay.h>`, `<bcm63xx_cpu.h>`, `<bcm63xx_io.h>`, `<bcm63xx_regs.h>`, `<bcm63xx_reset.h>`
- Representative call dependencies: `bcm63xx_reset_bits_init()` -> `BCMCPU_IS_3368()`, `BCMCPU_IS_6328()`, `BCMCPU_IS_6338()`, `BCMCPU_IS_6348()`, `BCMCPU_IS_6358()`, `BCMCPU_IS_6362()`; `__bcm63xx_core_set_reset()` -> `spin_lock_irqsave()`, `bcm_perf_readl()`, `bcm_perf_writel()`, `spin_unlock_irqrestore()`; `bcm63xx_core_set_reset()` -> `__bcm63xx_core_set_reset()`

## Integration Points
Consumed by clock and peripheral setup code that has to bounce blocks in and out of reset.

## Risks
- The main risk is tight coupling to board or SoC-specific assumptions with limited self-validation in the file itself.

## Test/Build Signals
- Boot signal: this file participates in init sequencing via `postcore_initcall(bcm63xx_reset_bits_init)`.
