# Research: sources/linux/arch/mips/bcm47xx/irq.c

## Purpose
Implements BCM47xx interrupt dispatch and architecture IRQ initialization, including optional BCMA MIPS74K vector remapping.

## Important APIs/Data Structures
- Key functions: `plat_irq_dispatch()`, `arch_init_irq()`
- Notable macros/constants: `DEFINE_HWx_IRQDISPATCH`

## Control Flow
Runtime IRQ flow enters `plat_irq_dispatch()`, which decodes CP0 cause/status bits and invokes `do_IRQ()` on the pending line. Boot-time initialization runs through `arch_init_irq()`: it may program BCMA interrupt-mask registers, adjusts `cp0_compare_irq` for the timer case, initializes generic CPU IRQ support, and installs vectored handlers with `set_vi_handler()` when the CPU supports VINT.

## Dependencies
- Headers: `"bcm47xx_private.h"`, `<linux/types.h>`, `<linux/interrupt.h>`, `<linux/irq.h>`, `<asm/setup.h>`, `<asm/irq_cpu.h>`, `<bcm47xx.h>`
- Representative call dependencies: `plat_irq_dispatch()` -> `read_c0_cause()`, `read_c0_status()`, `clear_c0_status()`, `do_IRQ()`; `arch_init_irq()` -> `mm_init()`, `bcm47xx_bus_setup()`, `bcma_write32()`, `BCMA_MIPS_MIPS74K_INTMASK()`, `mips_cpu_irq_init()`, `pr_info()`

## Integration Points
Provides the MIPS arch hooks `plat_irq_dispatch()` and `arch_init_irq()`. It depends on BCM47xx bus setup having already exposed BCMA state when the BCMA-specific path is compiled.

## Risks
- The code writes architecture or SoC control registers directly, so ordering and constant correctness are critical.

## Test/Build Signals
- There are no dedicated tests in this file; validation is primarily compile coverage plus successful boot or tool execution.
