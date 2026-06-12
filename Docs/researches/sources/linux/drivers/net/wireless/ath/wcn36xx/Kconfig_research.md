# Research: sources/linux/drivers/net/wireless/ath/wcn36xx/Kconfig

## Purpose
`Kconfig` declares configuration options for the Qualcomm Atheros WCN3660/WCN3680 `wcn36xx` driver and its debugfs support.

## Important APIs and Data Structures
The important symbols are `CONFIG_WCN36XX`, a tristate driver option, and `CONFIG_WCN36XX_DEBUGFS`, a boolean debugfs option dependent on the driver.

## Control Flow
Kconfig dependency resolution controls whether the driver can be built. `WCN36XX` depends on `MAC80211`, `HAS_DMA`, and optional availability or absence of `QCOM_WCNSS_CTRL` and `RPMSG`. `WCN36XX_DEBUGFS` depends on `WCN36XX`.

## Dependencies
The driver option depends on mac80211, DMA support, Qualcomm WCNSS control compatibility, and RPMSG compatibility. The debugfs option depends only on the main driver symbol in this file.

## Integration Points
The Makefile uses `CONFIG_WCN36XX` to build `wcn36xx.o`. `debug.c` and `debug.h` conditionally compile debugfs support based on `CONFIG_WCN36XX_DEBUGFS`.

## Risks
Incorrect dependencies can allow builds on platforms without required transport/control infrastructure or hide valid build configurations. The help text says debugfs defaults are user choice; no default is specified in this file.

## Test and Build Signals
Kconfig tests should verify `WCN36XX` appears only with mac80211 and DMA, can be built as module, and that toggling `WCN36XX_DEBUGFS` changes debugfs code paths without affecting non-debug builds.
