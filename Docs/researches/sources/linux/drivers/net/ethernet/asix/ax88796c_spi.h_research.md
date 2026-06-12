# Research: sources/linux/drivers/net/ethernet/asix/ax88796c_spi.h

## Purpose
This header defines the AX88796C SPI transport contract: command opcodes, reusable SPI state, status layout, helper prototypes, and inline register/status wrappers.

## Important APIs/Data Structures
- SPI opcodes include read/write register, read status, read RXQ, write TXQ, bidirectional write queue, and exit power-down.
- `struct axspi_data` stores the `spi_device`, reusable RX message/transfers, command/read buffers, and compression flag.
- `struct spi_status` stores ISR bits and a status byte with `AX_STATUS_READY`.
- Inline wrappers `AX_READ`, `AX_WRITE`, `AX_READ_STATUS`, and `AX_WAKEUP` hide the underlying helper names.

## Control Flow
The header has no runtime control flow. It provides the state and helper surface used by higher-level driver code to perform SPI operations.

## Dependencies
It includes Linux SPI and integer type declarations. It is included by `ax88796c_main.h`, making SPI state part of the main device object.

## Integration Points
`ax88796c_spi.c` implements the declared helpers. `ax88796c_main.c` and `ax88796c_ioctl.c` depend on the inline wrappers for register, MDIO, reset, interrupt, checksum, and packet data movement.

## Risks
The command buffers are mutable per device and must be protected by `spi_lock` in higher layers. The compression flag affects command lengths and must match hardware `SPICR_RCEN/QCEN` state after reset.

## Test/Build Signals
Build signals are successful inclusion across all AX88796C objects. Runtime signals are correct register values, status readiness, and SPI transfers under both compressed and uncompressed modes.
