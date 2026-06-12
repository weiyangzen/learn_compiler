# Research: sources/linux/include/linux/spi/sh_msiof.h

## Purpose
This header defines register offsets, bitfields, mode constants, and platform data for the Renesas/SuperH MSIOF SPI controller.

## Important APIs/data structures
Macros describe transmit/receive mode registers, clock select, control, FIFO, status, interrupt enable, and data registers. Bitfields cover SPI/LR/pulse sync modes, polarity, bit order, delays, group/word lengths, baud-rate divisors, FIFO watermarks, DMA enables, and error/status bits. `struct sh_msiof_spi_info` provides FIFO overrides, chip-select count, host/target mode, DMA IDs, and timing delay fields.

## Control flow
The controller driver uses platform data to choose mode and resources, then programs MSIOF registers using the defined masks. Transfers rely on status/interrupt/DMA bits to move data and detect FIFO or sync errors.

## Dependencies
It depends on bitfield and bit macro headers.

## Integration points
The header connects Renesas/SuperH board data and DMA identifiers with the SPI controller implementation.

## Risks
The same bit definitions are reused across transmit and receive registers, so programming must target the correct register. FIFO override and DMA IDs must match hardware. Host/target mode selection changes transfer direction and signaling expectations.

## Test/build signals
Build signals include MSIOF driver compilation. Runtime signals include correct clocking, FIFO watermark behavior, DMA operation, and error interrupt handling.
