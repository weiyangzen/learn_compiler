# Research: sources/linux/arch/mips/include/asm/sibyte/bigsur.h

## Purpose
This header is the board-description layer for the BCM91x80A/B "BigSur" platform. It binds generic SiByte infrastructure to concrete board peripherals such as LEDs, IDE, and PCMCIA by assigning chip selects, physical addresses, and GPIO-derived interrupt numbers.

## Important APIs/Data Structures
The important exported symbols are board constants rather than functions:
- `SIBYTE_BOARD_NAME`
- `SIBYTE_HAVE_PCMCIA`
- `SIBYTE_HAVE_IDE`
- `LEDS_CS` / `LEDS_PHYS`
- `IDE_CS` / `IDE_PHYS` / `K_GPIO_GB_IDE` / `K_INT_GB_IDE`
- `PCMCIA_CS` / `PCMCIA_PHYS` / `K_GPIO_PC_READY` / `K_INT_PC_READY`

All of them are gated by board or feature conditionals, so the header acts as a compile-time board capability map.

## Control Flow
There is no runtime logic. The control flow is entirely preprocessor-driven:
1. If `CONFIG_SIBYTE_BIGSUR` is set, the board name and availability flags are defined.
2. If IDE support is considered present, the IDE chip-select, physical base, and interrupt-source mapping become visible.
3. If PCMCIA support is considered present, the PCMCIA window and ready interrupt mapping become visible.

Consumers use these definitions to route board-init and driver setup.

## Dependencies
The header directly includes:
- `asm/sibyte/sb1250.h`
- `asm/sibyte/bcm1480_int.h`

The first brings in shared SoC declarations; the second is needed because board interrupt constants are defined in terms of GPIO interrupt-source numbering.

## Integration Points
This file integrates with:
- `board.h`, which conditionally includes it and exposes LED helpers.
- Generic-bus or PCMCIA setup code that uses the chip-select and physical-window constants.
- IDE/PCMCIA driver glue that maps GPIO lines to interrupt numbers.

It is the board-specific end of a larger chain: SoC interrupt numbering and bus windows come from common headers, and this file narrows them to the BigSur board layout.

## Risks
- Everything here is hardcoded. A wrong physical address or chip-select number will direct traffic to the wrong external device window.
- Capability macros are config-dependent; consumer code must tolerate symbols being absent when BigSur is not enabled.
- Interrupt numbers are derived from GPIO indices, so they rely on the correctness of the underlying GPIO interrupt namespace.

## Test/Build Signals
The main signals are compile-time:
- BigSur-specific code should compile only when `CONFIG_SIBYTE_BIGSUR` is enabled.
- Consumers should not reference IDE or PCMCIA macros unless the corresponding feature macros are visible.

At runtime, successful LED, IDE, or PCMCIA bring-up would validate the hardcoded addresses and GPIO interrupt mappings.
