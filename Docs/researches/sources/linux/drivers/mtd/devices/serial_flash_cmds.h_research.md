# Research: sources/linux/drivers/mtd/devices/serial_flash_cmds.h

## Purpose
This header centralizes serial flash command opcodes and capability flags used by the ST SPI FSM driver and related serial flash code.

## Important APIs/Data Structures
- Opcode definitions for volatile configuration register access: `SPINOR_OP_WRVCR` and `SPINOR_OP_RDVCR`.
- SFDP-style write opcodes for single, dual, and quad I/O page program variants.
- Capability masks grouped into single, dual, and quad feature spaces.
- Flags describe read/write support, fast read, erase sizes, chip erase, 32-bit addressing, reset support, and DYB locking.

## Control Flow
The header has no runtime control flow. Drivers consume the flags in preference tables and branch logic to choose command sequences.

## Dependencies
- No included headers are required by this file.
- Consumers are expected to combine these constants with SPI NOR UAPI/internal opcode definitions.

## Integration Points
- Included by `st_spi_fsm.c` to populate `flash_info.flags` and read/write sequence selection tables.
- Capability flags form the contract between device tables and controller-specific sequence generation.

## Risks
- Flag bit assignments are shared assumptions; collisions or incorrect masks would cause unsupported command paths to be selected.
- The header name suggests generic use, but the defined command subset is narrow and driver-oriented.
- Some opcodes overlap vendor-specific meanings, so consumers must account for chip family context.

## Test/Build Signals
- Compile failures in consumers would catch missing or renamed constants.
- Runtime validation is indirect: correct flags should lead to successful JEDEC probe, sequence setup, and MTD I/O.
