# Research: sources/linux/arch/mips/jazz/irq.c

## Purpose
Implements Jazz interrupt controller setup and dispatch, including the R4030 local IRQ controller, i8259 initialization, and the platform clock-event device backed by the R4030 timer.

## Important APIs/Data Structures
Important functions and structures are `enable_r4030_irq`, `disable_r4030_irq`, `init_r4030_ints`, `arch_init_irq`, `plat_irq_dispatch`, `plat_time_init`, `r4030_timer_interrupt`, and the `r4030_irq_type` / `r4030_clockevent` descriptors.

## Control Flow
Boot code wires fixed TLB mappings for platform registers, initializes i8259, CPU IRQ, and R4030 local IRQ handling, then enables CPU interrupt masks. At runtime `plat_irq_dispatch` inspects CP0 pending bits to route timer, EISA, or local interrupts, while `plat_time_init` registers the periodic timer event source.

## Dependencies
Depends on generic IRQ and clockevent frameworks, `asm/jazz.h` register definitions, R4030 accessors, i8259 helpers, and low-level TLB helpers such as `add_wired_entry`.

## Integration Points
Integrated with the MIPS exception path through `plat_irq_dispatch`, with the clockevents core through `r4030_clockevent`, and with board setup that maps the MMIO windows used here.

## Risks
Interrupt routing is register- and bit-position-sensitive. The hardcoded TLB wiring and CPU mask setup are fragile, and the panic on unimplemented local IRQ source means unknown interrupt states can halt the machine.

## Test/Build Signals
Build signals are the platform object link and clockevent/IRQ framework integration. Runtime confidence comes from boot-time interrupt delivery, timer ticks at `HZ == 100`, and working device IRQs on Jazz systems.
