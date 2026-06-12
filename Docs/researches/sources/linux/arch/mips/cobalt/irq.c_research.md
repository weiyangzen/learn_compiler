# Research: sources/linux/arch/mips/cobalt/irq.c

## Purpose
- Implements Cobalt interrupt dispatch and initialization across CPU interrupt lines, the GT641xx bridge, and the cascaded i8259 PIC.

## Important APIs and Data Structures
- `plat_irq_dispatch()` examines pending cause/status bits and dispatches GT641xx, PIC, or direct CPU IRQ lines.
- `arch_init_irq()` initializes CPU IRQs, GT641xx IRQs, and i8259 IRQs, then requests cascade placeholders on the cascade lines.

## Control Flow
- Runtime dispatch prioritizes GT641xx on IP2, then the i8259 cascade on IP6, then direct CPU lines IP3/IP4/IP5/IP7, otherwise treats the event as spurious.
- Boot initialization wires up all interrupt controllers and requests `no_action` handlers on the cascade IRQs so the hierarchy is visible to Linux.

## Dependencies
- Depends on `asm/i8259.h`, `asm/irq_gt641xx.h`, GT64120 hardware helpers, and architecture IRQ glue.

## Integration Points
- Serves as the architecture IRQ entry point via `arch_init_irq()` and `plat_irq_dispatch()`.

## Risks
- If cascade requests fail, the system still boots but logs errors and may lose interrupts routed through those controllers.

## Test/Build Signals
- Signals include successful cascade IRQ requests and correct routing of bridge, PIC, and CPU interrupts at runtime.
