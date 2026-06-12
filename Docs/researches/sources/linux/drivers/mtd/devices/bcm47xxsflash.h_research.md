# Research: sources/linux/drivers/mtd/devices/bcm47xxsflash.h

## Purpose
This header defines constants and private structures for the BCM47xx BCMA serial flash MTD driver. It contains the ChipCommon opcode encodings, status bits, flash type enum, and per-device state structure.

## Important APIs and Data Structures
- Window size: `BCM47XXSFLASH_WINDOW_SZ`.
- ST opcode constants such as `OPCODE_ST_WREN`, `OPCODE_ST_PP`, `OPCODE_ST_SE`, `OPCODE_ST_SSE`, and `OPCODE_ST_READ4B`.
- Atmel opcode constants for page read, status, buffer writes, page erase, and buffer program operations.
- Status bits: `SR_ST_WIP`, `SR_ST_WEL`, `SR_AT_READY`, and related masks.
- `enum bcm47xxsflash_type` and `struct bcm47xxsflash`.

## Control Flow
The header has no runtime control flow by itself. The `.c` file uses the opcode constants in command helper paths and switches on `enum bcm47xxsflash_type` to select ST or Atmel flows.

## Dependencies
It includes `<linux/mtd/mtd.h>` for embedded `struct mtd_info` and forward-declares `struct bcma_drv_cc`. It expects size macros such as `SZ_16M` to be available through included kernel headers.

## Integration Points
`bcm47xxsflash.c` includes this header as its private contract. The `cc_read` and `cc_write` function pointers let the driver abstract access to BCMA ChipCommon registers while keeping flash operations common.

## Risks
Opcode constants are hardware contracts; wrong values can corrupt flash or leave chip select asserted. `struct bcm47xxsflash` combines MTD identity, MMIO window, BCMA controller pointer, and flash geometry, so lifetime must match platform device lifetime.

## Test and Build Signals
Build signal is successful compilation of `bcm47xxsflash.c`. Runtime confidence comes from ST and Atmel command paths using the expected opcodes and status bits on real BCMA serial flash hardware.
