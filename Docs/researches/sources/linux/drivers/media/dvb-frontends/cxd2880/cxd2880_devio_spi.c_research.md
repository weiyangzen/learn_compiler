# Research: sources/linux/drivers/media/dvb-frontends/cxd2880/cxd2880_devio_spi.c

## Purpose
Adapts the generic `cxd2880_io` register interface to the CXD2880 SPI command protocol.

## Important APIs/Data Structures
`cxd2880_io_spi_create()` fills a `struct cxd2880_io` with SPI-backed callbacks. Static helpers `cxd2880_io_spi_read_reg()` and `cxd2880_io_spi_write_reg()` form command frames for system and demod targets. `BURST_WRITE_MAX` limits writes to 128 data bytes.

## Control Flow
Reads validate pointers and register range, select command `0x0b` for SYS or `0x0a` for DMD, then loop in chunks of up to 255 bytes through `spi->write_read()`. Writes validate size/range, select `0x0f` for SYS or `0x0e` for DMD, copy payload after the header, add a SYS trailing byte, and call `spi->write()`.

## Dependencies
Depends on `cxd2880_io`, `cxd2880_spi`, common helpers, and target definitions from the tuner-demod headers.

## Integration Points
This file is the register-transaction bridge between Linux SPI transport and all higher tuner/demodulator control code.

## Risks
Incorrect target selection, address overflow, or burst sizing can corrupt hardware state. The write path rejects writes larger than 128 bytes even though its loop structure resembles chunking.

## Test/Build Signals
Build requires callbacks matching `struct cxd2880_io`. Hardware validation should check single-byte writes, multi-byte reads, SYS vs DMD bank access, and failures from the underlying SPI callbacks.
