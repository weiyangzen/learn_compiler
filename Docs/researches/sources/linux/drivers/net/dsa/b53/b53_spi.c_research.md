# Research: sources/linux/drivers/net/dsa/b53/b53_spi.c

## Purpose
This file implements the SPI transport backend for B53 switches. It converts common B53 register reads/writes into SPI command sequences, binds SPI/OF device IDs, and registers the common B53 DSA switch.

## Important APIs/data structures
`b53_spi_ops` implements `struct b53_io_ops` for 8/16/32/48/64-bit register access. SPI protocol constants define command/status bits, normal read/write commands, page select, and the data window. Helper functions handle status clearing, page selection, read acknowledgement polling, and little-endian packing/unpacking with unaligned helpers.

## Control flow
Each access clears the SPI status flag, selects the target page, then issues a register-specific operation. Reads first send a normal read command for the target register, poll `B53_SPI_STATUS` until read acknowledgement appears, then read data from `B53_SPI_DATA`. Writes build a command buffer containing write opcode, register offset, and packed little-endian value, then send it with `spi_write`. Probe allocates the common B53 device with `b53_spi_ops`, attaches optional platform data, registers the switch, and stores driver data. Remove/shutdown delegate to common DSA helpers.

## Dependencies
The backend depends on the SPI core, unaligned little-endian helpers, delay helpers, platform data, and common B53 headers. It has no local PHY read/write hooks, so common PHY access falls back where possible through switch registers.

## Integration points
It registers a `spi_driver` named `b53-switch`, with OF compatibles and SPI IDs for BCM5325/5365/5395/5397/5398/53115/53125/53128. All switch semantics after registration are handled by `b53_common.c`.

## Risks
Polling loops are bounded and return `-EIO` if status or read-ack bits do not settle. The protocol is little-endian on the wire; incorrect packing would corrupt wider register accesses. The 48-bit write path intentionally sends only 8 bytes of a 10-byte buffer, so buffer sizing and length arithmetic must remain exact.

## Test/build signals
Build signals require SPI and B53. Runtime signals include successful page select, status clearing, read acknowledgement, common switch detection/registration, and correct 48/64-bit MIB or ARL accesses over SPI.
