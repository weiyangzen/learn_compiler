# Research: sources/linux/drivers/gpib/agilent_82350b/agilent_82350b.h

## Purpose
- Defines private data, PCI IDs, BAR layouts, register offsets, bit masks, and helpers for the Agilent 82350B-family GPIB driver.
- Captures hardware differences for 82350A, 82350B, and 82351A boards.

## Important APIs/Data Structures
- `struct agilent_82350b_priv` embeds `struct tms9914_priv` and stores PCI device, mapped register windows, IRQ, mode/event bits, model, and FIFO-use flag.
- Enums define PCI vendor/device/subdevice IDs, model identifiers, BAR indices, GPIB registers, card-mode bits, interrupt/event bits, stream status, internal config, SRAM access control, and BORG bits.
- `agilent_82350b_fifo_is_halted()` reads stream status to decide whether to restart FIFO streaming.
- `agilent_82350b_fifo_size` defines the accelerated SRAM block size.

## Control Flow
- The header itself has no standalone runtime control flow.
- The C file uses these constants when mapping PCI resources, configuring interrupts, programming transfer counters, and controlling FIFO streaming.

## Dependencies
- Depends on private GPIB headers `gpibP.h`, `plx9050.h`, and `tms9914.h`.
- Assumes Linux MMIO `readb()` access semantics for the inline helper.

## Integration Points
- Provides the private hardware contract between the board driver and TMS9914 common code.
- Encodes PCI resource topology consumed by attach code.

## Risks
- Incorrect register offsets or bit masks would compile cleanly but break hardware access.
- Model-specific BAR enums are easy to mix up because 82350A and 82350B layouts differ.
- Inline MMIO helper assumes `gpib_base` is valid and mapped.

## Test/Build Signals
- Compile coverage of `agilent_82350b.c` checks symbol availability.
- Runtime signals are indirect: correct BAR mapping, FIFO restart behavior, interrupt enable/status handling, and successful SRAM transfers.
