# Research: sources/linux/arch/mips/loongson2ef/common/irq.c

## Purpose
- Implements the generic first-level interrupt plumbing shared by Loongson 2E/2F boards.

## Important APIs/Data Structures
- `bonito_irqdispatch()` reads `LOONGSON_INTISR`/`LOONGSON_INTEN`, works around a DMA completion issue, and forwards the first pending Bonito interrupt with `do_IRQ()`.
- `plat_irq_dispatch()` extracts MIPS pending bits from CP0 cause/status and hands board-specific routing to `mach_irq_dispatch()`.

## Control Flow
- During init `arch_init_irq()` disables global interrupt delivery, clears steering and masks all Loongson interrupt lines, then delegates detailed setup to `mach_init_irq()`.

## Dependencies
- Relies on platform registers from `loongson.h`, board-supplied `mach_irq_dispatch()` and `mach_init_irq()`, and generic MIPS interrupt helpers.

## Integration Points
- Shared by both Fuloong and Lemote 2F board IRQ files, which supply the second-stage dispatch policy.

## Risks
- The DMA polling workaround can stall interrupt latency, and the dispatcher only services the first set bit, so masking bugs can starve other devices.

## Test/Build Signals
- Expected signals are successful timer/device interrupt delivery and no storm of spurious interrupts during early boot.
