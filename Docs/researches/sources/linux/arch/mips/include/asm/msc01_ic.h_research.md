# Research: sources/linux/arch/mips/include/asm/msc01_ic.h

## Purpose
This header defines the register map and initialization interface for the MSC01 interrupt controller used by SOC-it/Malta-class systems.

## Important APIs/data structures
- Register offset and absolute-address macros for reset, enable/disable masks, raw/masked status, priority level, vector base, EOI, configuration, timer, and interrupt setup registers.
- Bitfield masks/shifts for `RST`, `LVL`, `RAMW`, `GENA`, `CFG`, `TCFG`, and `SUP`.
- `msc_irqmap_t`: simple IRQ routing descriptor with `im_irq`, `im_type`, and `im_lvl`.
- `MSC01_IRQ_LEVEL` / `MSC01_IRQ_EDGE`.
- External functions `init_msc_irqs()` and `ll_msc_irq()`.

## Control flow
1. Board code constructs an array of `msc_irqmap_t` entries describing hardware line mapping.
2. `init_msc_irqs()` consumes the base address, IRQ base, mapping table, and entry count to program the interrupt controller.
3. Low-level interrupt entry eventually dispatches through `ll_msc_irq()`.

## Dependencies
- Relies on an externally defined `MSC01_IC_REG_BASE`.
- Consumed by Malta/SOC-it interrupt setup code.

## Integration points
- Core interrupt-controller bring-up for MSC01-based boards.
- Interval timer and vector-base configuration for systems using this IC.

## Risks
- Because `MSC01_IC_REG_BASE` is external to the header, inclusion without board context is incomplete.
- Mapping errors in `msc_irqmap_t` or priority/edge programming lead to misrouted or lost interrupts.
- Raw absolute-address macros assume the controller is directly accessible at the chosen base.

## Test/build signals
- Build signal is successful use by board-specific interrupt initialization code.
- Runtime signals are correct interrupt masking, vectoring, and low-level IRQ dispatch on MSC01 systems.
