# Research: sources/linux/arch/mips/bcm63xx/cpu.c

## Purpose
Detects BCM63xx SoC identity, revision, register-map base tables, interrupt-map tables, CPU clock, and installed RAM size.

## Important APIs/Data Structures
- Key functions: `bcm63xx_get_cpu_rev()`, `bcm63xx_get_cpu_freq()`, `bcm63xx_get_memory_size()`, `detect_cpu_clock()`, `detect_memory_size()`, `bcm63xx_cpu_init()`
- Exported symbols: `bcm63xx_regs_base`, `bcm63xx_irqs`, `bcm63xx_cpu_id`, `bcm63xx_get_cpu_rev`

## Control Flow
`bcm63xx_cpu_init()` validates execution on CPU0, reads CP0 PRID and hardware identification registers, selects SoC-specific register and IRQ tables, and then computes CPU frequency and RAM size via `detect_cpu_clock()` and `detect_memory_size()` before logging the result.

## Dependencies
- Headers: `<linux/kernel.h>`, `<linux/export.h>`, `<linux/cpu.h>`, `<asm/cpu.h>`, `<asm/cpu-info.h>`, `<asm/mipsregs.h>`, `<bcm63xx_cpu.h>`, `<bcm63xx_regs.h>`, `<bcm63xx_io.h>`, `<bcm63xx_irq.h>`
- Representative call dependencies: `detect_cpu_clock()` -> `bcm63xx_get_cpu_id()`, `bcm_misc_readl()`, `bcm_perf_readl()`, `bcm_ddr_readl()`, `panic()`

## Integration Points
Exports `bcm63xx_regs_base`, `bcm63xx_irqs`, and `bcm63xx_cpu_id`, which are foundational dependencies for the BCM63xx support subtree.

## Risks
- Unsupported hardware IDs or malformed boot state can hard-stop boot because this file uses `panic()` in some failure paths.
- The code writes architecture or SoC control registers directly, so ordering and constant correctness are critical.

## Test/Build Signals
- There are no dedicated tests in this file; validation is primarily compile coverage plus successful boot or tool execution.
