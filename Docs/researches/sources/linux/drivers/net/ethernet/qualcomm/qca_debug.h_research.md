# Research: sources/linux/drivers/net/ethernet/qualcomm/qca_debug.h

## Purpose
This header declares the QCA7000 SPI driver's debugfs and ethtool setup functions.

## Important APIs/Data Structures
- `qcaspi_init_device_debugfs(struct qcaspi *qca)` creates debugfs diagnostics.
- `qcaspi_remove_device_debugfs(struct qcaspi *qca)` removes debugfs diagnostics.
- `qcaspi_set_ethtool_ops(struct net_device *dev)` installs ethtool callbacks.

## Control Flow
The header has no runtime flow. It provides declarations implemented in `qca_debug.c`.

## Dependencies
It includes `qca_spi.h` for `struct qcaspi` and `struct net_device` availability through that header.

## Integration Points
`qca_spi.c` uses all declared functions during netdev setup, probe, and remove. The debug implementation also depends on low-level register helpers from `qca_7k.c`.

## Risks
The header is SPI-specific despite the generic `qca_debug` name. Callers must only pass initialized QCA SPI private state and netdevs using the QCA SPI layout.

## Test/Build Signals
Compile-time signal is successful QCA SPI linkage with `qca_debug.c`. Runtime signal is ethtool/debugfs availability on the registered QCA SPI netdev.
