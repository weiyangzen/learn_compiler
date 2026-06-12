# Research: sources/linux/drivers/input/rmi4/rmi_spi.c

## Purpose
Implements the SPI transport for Synaptics RMI4 devices. It converts RMI register reads/writes into SPI messages, supports page selection, optional per-byte delays, OF/platform SPI timing parameters, and RMI transport registration.

## Important APIs/Data Structures
`enum rmi_spi_op` lists supported SPI command formats. `struct rmi_spi_cmd` carries operation and address. `struct rmi_spi_xport` wraps the transport, SPI device, page mutex/current page, DMA-capable RX/TX buffers, transfer arrays, and transfer counts. `rmi_spi_ops` supplies `read_block` and `write_block`.

## Control Flow
Probe rejects half-duplex controllers, reads OF or platform SPI data, applies bits-per-word/mode, calls `spi_setup()`, initializes transport state, allocates transfer pools, sets page 0, and registers the RMI transport with cleanup action. `rmi_spi_xfer()` builds command bytes, grows buffers up to the 255-byte limit, adds one transfer or per-byte delayed transfers, calls `spi_sync()`, and copies RX data out. Read/write ops lock the page mutex, set the page when needed, and issue the SPI command.

## Dependencies
Depends on Linux SPI APIs, OF helpers for `syna,rmi4-spi` and delay properties, RMI transport registration, RMI driver PM callbacks, and DMA-safe managed allocations.

## Integration Points
The `spi_driver` named `rmi4_spi` binds by SPI ID or OF compatible and exposes `proto_name = "spi"` to the RMI core. The generic RMI driver performs all function I/O through these ops and receives IRQ/platform data through `xport.pdata`.

## Risks
The source snapshot has a stray closing brace after `rmi_spi_xfer()` and `rmi_set_page()` appears to update `page` only when `ret` is nonzero, both high-risk compile/runtime signals. Buffer length is capped at 255 bytes, so callers must split larger operations elsewhere. Page calculation masks with `0x80`, which is protocol-specific and easy to misread.

## Test/Build Signals
Build signals include `module_spi_driver(rmi_spi_driver)`, OF match table, and `rmi_spi_ops`. Runtime tests should cover page changes, read/write transfers with and without per-byte delays, 255-byte boundary rejection, half-duplex rejection, PM callbacks, and transport unregister cleanup.
