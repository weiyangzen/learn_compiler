# Research: sources/linux/arch/mips/include/asm/mach-au1x00/gpio-au1300.h

## Purpose
This header provides inline GPIO support for the Au1300 GPIC-based GPIO block. It defines the valid GPIO range, GPIC base mapping, and direct helpers for value read/write, direction control, IRQ translation, validity checks, and reading power-on pin levels.

## Important APIs/Data Structures
There are no structs beyond a forward declaration of `gpio_chip`. Important helpers are `au1300_gpio_get_value()`, `au1300_gpio_direction_input()`, `au1300_gpio_set_value()`, `au1300_gpio_direction_output()`, `au1300_gpio_to_irq()`, `au1300_irq_to_gpio()`, `au1300_gpio_is_valid()`, and `au1300_gpio_getinitlvl()`.

## Control Flow
Consumers operate on logical GPIO numbers which the helpers translate into GPIC bank offsets and bit positions using the macros from `au1000.h`. Writes go straight to GPIC registers with explicit memory barriers, while IRQ conversion is a simple arithmetic mapping from GPIO number to the contiguous GPIC interrupt block.

## Dependencies
The header depends on `addrspace.h`, `io.h`, and `au1000.h` for KSEG1 mapping, raw MMIO access, GPIC register constants, and CPU-type discovery.

## Integration Points
It integrates the Au1300 GPIO controller with the generic GPIO and IRQ layers and uses the GPIC register definitions from `au1000.h` rather than duplicating them. It is the Au1300-specific companion to the broader multi-SoC GPIO support in `gpio-au1000.h`.

## Risks
This contract assumes Au1300 semantics only; `au1300_gpio_is_valid()` explicitly rejects other CPU types. GPIOs above 63 also cannot report reset-time levels through `au1300_gpio_getinitlvl()`, so consumers must understand that the helper exposes only a subset of the hardware state.

## Test/Build Signals
Compile-time signals are limited to MMIO/helper availability. Runtime signals are correct GPIC bank selection, reliable GPIO read/write behavior, valid IRQ numbering, and accurate capture of power-on levels for supported pins.
