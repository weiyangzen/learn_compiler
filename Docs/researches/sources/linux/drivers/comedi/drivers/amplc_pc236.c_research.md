# Research: sources/linux/drivers/comedi/drivers/amplc_pc236.c

## Purpose
- Implements the ISA front-end Comedi driver for the Amplicon PC36AT board.
- Creates one 8255 digital-I/O subdevice and, when an IRQ is supplied, one pseudo-DI command subdevice for external-trigger wakeups.
- Delegates the real subdevice wiring to `amplc_pc236_common_attach()`.

## Important APIs and Data Structures
- `pc236_attach()`: allocates driver-private state, requests the I/O region, and calls the common attach helper.
- `pc236_boards[]`: tiny board-name table for the Comedi legacy board-selection interface.
- `struct pc236_private` from the shared header is allocated here even though most logic lives in the common helper.

## Control Flow
- `pc236_attach()` requests the 4-byte I/O region at the user-selected base and then calls `amplc_pc236_common_attach(dev, dev->iobase, it->options[1], 0)`.
- The common helper creates the 8255 subdevice and optional IRQ-backed pseudo-input subdevice.
- Detach is handled generically through `comedi_legacy_detach`.

## Dependencies
- Depends directly on `amplc_pc236.h` and indirectly on `amplc_pc236_common.c`.
- Uses legacy Comedi attach/detach infrastructure.
- Uses standard port-region checking.

## Integration Points
- This is the ISA counterpart to the shared PC236 support used by other PC236-family drivers.
- IRQ option `[1]` is passed straight through to the shared helper, which decides whether the command-capable pseudo-input subdevice is exposed.
- The file contributes the board name and attach entry point but not the interrupt semantics.

## Risks
- Most functionality is elsewhere, so local changes here can easily desynchronize front-end assumptions from the common helper.
- Without an IRQ, the second subdevice remains unused and command-based wakeup behavior disappears.
- The hardware interrupt can only be physically disabled by removing the board jumper, as documented in the file comment.

## Test/Build Signals
- Built as a legacy Comedi driver through `module_comedi_driver(amplc_pc236_driver)`.
- The source labels the driver `Status: works`.
- Functional correctness depends on the shared helper object being built and linked.
