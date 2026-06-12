# Research: sources/linux/drivers/net/ethernet/asix/ax88796c_spi.c

## Purpose
This file implements the low-level SPI command transport for AX88796C register access, RX queue reads, TX queue writes, status reads, and wakeup from power-down.

## Important APIs/Data Structures
- `ax88796c_rx_cmd_buf` and `ax88796c_tx_cmd_buf` are command prefixes for RXQ/TXQ transfers.
- `axspi_wakeup()` sends `AX_SPICMD_EXIT_PWD`.
- `axspi_read_status()` sends `AX_SPICMD_READ_STATUS` and converts ISR endianness.
- `axspi_read_rxq()` builds a two-transfer `spi_message` for command plus RX payload.
- `axspi_write_txq()`, `axspi_read_reg()`, and `axspi_write_reg()` perform TXQ and register operations.

## Control Flow
Read/write helpers fill the reusable command buffer in `struct axspi_data`, then call SPI core helpers. RX queue reads copy the fixed command, shorten the command phase when compression is enabled, append a receive transfer, and execute `spi_sync()`. Register reads use a compressed or normal command length and return `0xffff` on SPI failure.

## Dependencies
The file depends on Linux SPI APIs, string helpers, endianness conversion, and command/state definitions from `ax88796c_spi.h`.

## Integration Points
`ax88796c_main.c` and `ax88796c_ioctl.c` call these helpers through `AX_READ`, `AX_WRITE`, `AX_READ_STATUS`, and `AX_WAKEUP` inline wrappers. The `comp` field is controlled by soft reset and ethtool private flags in the main driver.

## Risks
`axspi_read_rxq()` appends transfers to `ax_spi->rx_msg` without reinitializing the message in the helper, so callers must initialize/reinitialize the message appropriately before reuse. Register-read failures return `0xffff`, which can be confused with a legitimate register value unless callers also have error context. All helpers assume caller-side serialization.

## Test/Build Signals
Build verifies command definitions and SPI API usage. Runtime signals include successful register reads after reset, valid status reads, RXQ payload movement, TXQ writes, and correct behavior with compression both enabled and disabled.
