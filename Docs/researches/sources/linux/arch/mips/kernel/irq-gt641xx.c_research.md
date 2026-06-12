# Research: sources/linux/arch/mips/kernel/irq-gt641xx.c

## Purpose
This file implements interrupt chip support and dispatch logic for the GT641xx interrupt controller. It provides mask, ack, and dispatch behavior for the controller's internal interrupt lines.

## Important APIs/Data Structures
- `gt641xx_irq_chip` defines `.irq_ack`, `.irq_mask`, `.irq_mask_ack`, and `.irq_unmask`.
- `GT641XX_IRQ_TO_BIT()` maps Linux IRQ numbers into controller bit positions.
- `gt641xx_irq_dispatch()` scans the active cause bits and forwards the first live source to `do_IRQ()`.

## Control Flow
- `gt641xx_irq_init()` clears mask/cause registers and installs `handle_level_irq` handlers for bits 1 through 29.
- The low-level CPU interrupt path calls `gt641xx_irq_dispatch()`, which reads cause and mask, intersects them, and dispatches the first active line.
- Per-IRQ operations acquire `gt641xx_irq_lock` and modify `GT_INTRMASK_OFS` or `GT_INTRCAUSE_OFS`.

## Dependencies
- Depends on GT MMIO access macros from `<asm/gt64120.h>`.
- Reuses generic MIPS interrupt plumbing through `do_IRQ()` and `irq_set_chip_and_handler()`.

## Integration Points
- Intended for board code using a GT641xx bridge/controller as an interrupt source aggregator.
- The file plugs directly into the MIPS IRQ core and platform-specific dispatch chain.

## Risks
- Dispatch is first-match only and assumes controller semantics documented in the bit comments; incorrect interpretation can starve or misroute interrupts.
- Register access is lock-protected but still entirely manual, so wrong offsets or base setup would break all downstream IRQ handling.

## Test/Build Signals
- Initialization should leave all lines masked and registered with `handle_level_irq`.
- Runtime validation is successful dispatch of active controller lines and stable ack/mask behavior under interrupt load.
