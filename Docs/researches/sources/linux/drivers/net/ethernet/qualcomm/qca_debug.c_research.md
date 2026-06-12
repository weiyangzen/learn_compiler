# Research: sources/linux/drivers/net/ethernet/qualcomm/qca_debug.c

## Purpose
This file provides debugfs and ethtool support for the QCA7000 SPI network driver. It reports driver/device state, exposes ethtool stats and registers, and allows configuring the TX ring size.

## Important APIs/Data Structures
- `qcaspi_init_device_debugfs()` and `qcaspi_remove_device_debugfs()` manage an optional debugfs directory with an `info` file.
- `qcaspi_set_ethtool_ops()` attaches `qcaspi_ethtool_ops` to the netdev.
- `qcaspi_gstrings_stats` maps ethtool statistic names to `struct qcaspi_stats` field order.
- `qcaspi_spi_regs` lists internal registers included in ethtool register dumps.
- Etthool callbacks provide driver info, fixed 10 half-duplex link settings, stats, strings, register dump, and ring parameter get/set.

## Control Flow
When debugfs is enabled, setup creates a directory named after the netdev and an `info` file. Reading `info` prints RX buffer size, TX ring state/size, sync state, IRQ, flags, SPI speed/mode/chip-select, legacy mode, and burst length. Etthool stats copy the raw stats struct into the user buffer. Ring parameter updates park the SPI thread if running, clamp TX pending between min/max, and unpark it.

## Dependencies
The file depends on Linux debugfs, seq_file, ethtool, kthread parking, and QCA SPI register helpers. It includes `qca_7k.h`, `qca_debug.h`, and `qca_spi.h`.

## Integration Points
`qca_spi.c` calls `qcaspi_set_ethtool_ops()` during netdev setup and debugfs setup/remove during probe/remove. `qcaspi_get_regs()` reads hardware through `qcaspi_read_register()`.

## Risks
The stats export assumes `qcaspi_gstrings_stats` exactly matches `struct qcaspi_stats` layout. Register dumps ignore read errors and leave zeroed entries for missing data. Changing ring size while active relies on kthread park/unpark to stop TX safely. Debugfs exists only with `CONFIG_DEBUG_FS`, so diagnostic availability varies by build.

## Test/Build Signals
Build with QCA SPI and optionally debugfs. Runtime signals include `ethtool -S` showing all named stats, `ethtool -d` returning register values, `ethtool -g/-G` handling ring sizes, and debugfs `info` accurately reflecting sync and SPI state.
