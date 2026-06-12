# Research: sources/linux/drivers/spi/spi-fsl-spi.h

## Purpose
`spi-fsl-spi.h` defines the legacy Freescale SPI register layout and bit fields used by the MPC8xxx SPI driver and CPM helper code. It is a hardware definition header, not a standalone implementation.

## Important APIs/Data Structures
`struct fsl_spi_reg` describes the controller register block: optional GRLIB capability register, mode, event, mask, command, transmit, receive, and optional GRLIB slave-select register. Macros define SPMODE fields for loopback, clock polarity/phase, divisor, bit order, master enable, word length, prescaler, operation mode, and clock gap. GRLIB capability macros extract native chip-select support, chip-select count, and max word length. SPI event and mask bits define FIFO not-empty and not-full conditions.

## Control Flow
The header has no control flow. Its macros are consumed by `spi-fsl-spi.c` to compose hardware mode values, poll and clear interrupt events, enable interrupt masks, write transmit data, read receive data, manipulate GRLIB chip selects, and initialize the controller with `SPMODE_INIT_VAL`.

## Dependencies
The header relies on Linux fixed-width and endian-aware types available to including files. Register access is performed elsewhere through the big-endian helpers in `spi-fsl-lib.h`.

## Integration Points
`spi-fsl-spi.c` uses almost every field and macro in this header. `spi-fsl-cpm.c` also uses `struct fsl_spi_reg` and command/event definitions to start CPM transfers and clear interrupts. GRLIB support depends on `cap` and `slvsel`, while standard Freescale controllers use the common mode/event/mask/command/transmit/receive fields.

## Risks
The register layout includes GRLIB-specific fields in positions that may be reserved on Freescale hardware. Consumers must only touch `cap` and `slvsel` for the GRLIB variant. `SPMODE_LEN(x)` expects the encoded value, where 32-bit mode is represented specially by the main driver. Endianness is not encoded in this header and must be handled by callers.

## Test/Build Signals
Build validation comes from compiling `spi-fsl-spi.c` and `spi-fsl-cpm.c`. Runtime validation is indirect: correct SPMODE programming for mode/speed/word-size combinations, correct interrupt masking with SPIM_NE/SPIM_NF, correct event handling with SPIE_NE/SPIE_NF, and GRLIB chip-select behavior when capability bits are present.
