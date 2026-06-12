# Research: sources/linux/arch/mips/include/asm/mach-au1x00/gpio-au1000.h

## Purpose
This header implements inline GPIO and GPIO-to-IRQ helpers for Au1000, Au1500, Au1100, Au1550, and Au1200 systems. It encodes the two GPIO number spaces, per-SoC IRQ mapping quirks, and direct register operations for value/direction control and shared-interrupt enablement.

## Important APIs/Data Structures
There are no structs; the API is a set of inline functions and constants. Key helpers include `au*gpio*_to_irq()`, `au*irq_to_gpio()`, `alchemy_gpio1_*`, `alchemy_gpio2_*`, `alchemy_gpio1_input_enable()`, and `alchemy_gpio2_enable_int()/disable_int()`.

## Control Flow
GPIO consumers call the generic `alchemy_gpio*` helpers, which dispatch internally on `alchemy_get_cputype()` when IRQ mapping differs by SoC. Value and direction updates write directly to SYS or GPIO2 registers, while shared-interrupt handling toggles enable bits for multiplexed GPIO2 interrupt lines.

## Dependencies
This header includes `au1000.h` and depends on its interrupt bases, physical addresses, and SYS register offsets. It also assumes the presence of helpers like `alchemy_wrsys()`, `alchemy_rdsys()`, `alchemy_get_cputype()`, `KSEG1ADDR()`, and standard MMIO/IRQ primitives.

## Integration Points
It is the low-level bridge between generic Linux GPIO operations and the varied Alchemy GPIO hardware layouts. It also integrates with the SoC interrupt-controller model by providing the GPIO-to-IRQ translation rules needed by board and driver code.

## Risks
The same logical GPIO API fans out to several SoC-specific numbering quirks, including shared interrupt lines and sparse mappings. Misunderstanding the `GPIO200-215` space or the need for `alchemy_gpio1_input_enable()` on older parts can cause subtle input or interrupt failures.

## Test/Build Signals
Build signals include successful resolution of Alchemy helper symbols and register macros. Runtime validation is correct GPIO direction/value control, accurate IRQ mapping for each supported CPU type, and working shared-interrupt enable behavior on GPIO2 lines.
