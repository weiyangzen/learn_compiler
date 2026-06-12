# Research: sources/linux/drivers/spi/spi-ch341.c

## Purpose
Implements a USB-to-SPI controller driver for the Nanjing Qinheng CH341A adapter. It registers a SPI host over USB bulk endpoints and creates a default SPI device for users of the adapter.

## Important APIs/Data Structures
`struct ch341_spi_dev` stores the SPI controller, USB device, bulk pipes, RX URB/buffer, TX buffer, and created SPI device. Core callbacks are `ch341_transfer_one()` for bulk SPI stream commands and `ch341_set_cs()` for UIO-stream chip-select toggling. `ch341_config_stream()` and `ch341_enable_pins()` configure the adapter.

## Control Flow
USB probe locates bulk IN/OUT endpoints, allocates a devm SPI host, allocates RX and TX buffers plus a URB, submits a standing RX URB, configures controller callbacks, sends initial adapter stream configuration, enables pins, registers the SPI controller, and creates one `spi-ch341a` child. Transfers send a 32-byte-limited command packet beginning with `CH341A_CMD_SPI_STREAM`, then read the same data length back from the bulk IN pipe. Disconnect unregisters the child and controller, disables pins, kills the URB, and frees it.

## Dependencies
Depends on USB core, USB bulk messaging/URBs, SPI controller APIs, managed allocation, and CH341A command-stream constants derived from the adapter protocol.

## Integration Points
Binds USB VID/PID `1a86:5512` and exposes a dynamic SPI bus with `mode_bits = SPI_CPHA`. It creates `spi_board_info` with modalias `spi-ch341a`, so downstream binding is not DT/ACPI-based.

## Risks
Transfer length is capped to one CH341 packet; `len = min(32, trans->len + 1)` silently truncates longer SPI transfers rather than splitting them. `ch341_transfer_one()` assumes `tx_buf` and `rx_buf` are valid. The submitted RX URB is mainly status-drain plumbing while synchronous bulk reads also consume IN data, so USB endpoint behavior must be stable.

## Test/Build Signals
Build with USB and SPI host support. Runtime checks include probe on `1a86:5512`, pin enable/disable, CS toggle polarity, one-byte through 31-byte transfers, error handling for unplug during transfer, and disconnect without leaked URBs.
