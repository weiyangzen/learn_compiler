# Research: sources/linux/drivers/spi/spi-ljca.c

## Purpose
`spi-ljca.c` implements an SPI host bridge over Intel La Jolla Cove Adapter USB auxiliary devices. It packages SPI init, read, write, and write-read operations into LJCA command packets and exposes the bridge as a Linux `spi_controller`.

## Important APIs/data structures
- `enum ljca_spi_cmd` defines LJCA SPI protocol commands: init, read, write, write-read, and deinit.
- `struct ljca_spi_init_packet` and `struct ljca_spi_xfer_packet` are packed wire packets sent via `ljca_transfer()`.
- `struct ljca_spi_dev` stores the LJCA client, controller, platform SPI info, cached speed/mode, and fixed 60-byte input/output buffers.
- SPI callback `ljca_spi_transfer_one()` computes the adapter divider, initializes mode/speed, and invokes chunked transfers.

## Control flow
Probe receives an auxiliary LJCA device, allocates a devm SPI host, gets platform data (`struct ljca_spi_info`), sets mode bits for CPOL/CPHA, max speed 48 MHz, and registers the controller. `ljca_spi_transfer_one()` computes a divider from the requested transfer speed, calls `ljca_spi_init()` when mode/divider changed, then delegates to `ljca_spi_transfer()`. Transfers are split into `LJCA_SPI_MAX_XFER_SIZE` chunks, each wrapped in a packet carrying transfer id, completion flag, and LJCA index. Remove unregisters the controller and sends deinit.

## Dependencies
The file depends on the auxiliary bus LJCA client API, `ljca_transfer()`, SPI core, packed field helpers, and suspend/resume through `spi_controller_suspend()`/`spi_controller_resume()`. Source-visible module wiring uses `module_auxiliary_driver(ljca_spi_driver)`, `MODULE_DEVICE_TABLE(auxiliary, ljca_spi_id_table)`, and `MODULE_IMPORT_NS("LJCA")`.

## Integration points
The auxiliary match id is `usb_ljca.ljca-spi`, and the module imports namespace `LJCA`. It integrates with the parent USB LJCA MFD/auxiliary layer for transport and with the SPI core as a bus-number-auto-assigned controller.

## Risks
The adapter buffer is only 60 bytes, so chunk sizing is critical. `ljca_spi_read_write()` treats too-short replies or zero-length payloads as `-EIO`, but it copies the returned packet length without independently checking it against the requested chunk length. Speed divider calculation is compact and depends on controller max speed and adapter minimum encoding. No GPIO CS or advanced mode bits are exposed.

## Test/build signals
Source-level build signals include the auxiliary-driver declaration, LJCA namespace import, module metadata, and references to the LJCA transfer API. Runtime probe should create an SPI controller when the LJCA auxiliary device appears. Transfer testing should include read-only, write-only, write-read, and lengths greater than one LJCA packet to validate chunk ids and final-complete marking.
