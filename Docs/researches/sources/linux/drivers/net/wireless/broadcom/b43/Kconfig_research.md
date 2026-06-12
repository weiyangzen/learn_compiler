# Research: sources/linux/drivers/net/wireless/broadcom/b43/Kconfig

## Purpose
This file defines the configuration surface for the mac80211-based Broadcom 43xx `b43` driver, including bus support, PHY families, optional SDIO, PIO fallback, LED support, hardware RNG support, and debugfs/debug statistics.

## Important APIs and Data Structures
The main symbol is `B43`, a tristate depending on possible BCMA or SSB support, `MAC80211`, and `HAS_DMA`. Internal booleans `B43_BCMA` and `B43_SSB` are selected by the bus choice. Other symbols include `B43_PCI_AUTOSELECT`, `B43_PCICORE_AUTOSELECT`, `B43_SDIO`, `B43_BCMA_PIO`, `B43_PIO`, PHY selectors `B43_PHY_G`, `B43_PHY_N`, `B43_PHY_LP`, `B43_PHY_HT`, `B43_PHY_LCN`, `B43_PHY_AC`, plus `B43_LEDS`, `B43_HWRNG`, and `B43_DEBUG`.

## Control Flow
Selecting `B43` exposes a bus-type choice with BCMA, SSB, or both. That choice selects the internal bus symbols that control compilation and bus abstraction branches. Additional options then gate SDIO support, PIO fallback, PHY code, LED integration, hardware RNG, and debugfs/statistics. Broken LCN and AC PHY support is hidden behind `BROKEN`.

## Dependencies
The driver depends on mac80211, DMA support, firmware loading, CORDIC, and at least one Broadcom bus family. Some options depend on SSB or BCMA specifically, and LED/RNG options depend on the corresponding kernel subsystems being built in a compatible way.

## Integration Points
These symbols are consumed by the `b43/Makefile` and by `#ifdef CONFIG_B43_*` conditionals in B43 source and headers. They also select lower-level BCMA/SSB support such as SSB PCI host, SSB PCICORE, SSB SDIO host, SSB block I/O, and BCMA block I/O.

## Risks
Incorrect bus selection changes both build coverage and runtime device matching. PHY options default to broad support, but some are bus-constrained. `B43_DEBUG` explicitly adds expensive checks/statistics and debugfs access, so production configs should usually leave it disabled. The `B43_LEDS` and `B43_HWRNG` dependency expressions require module/built-in compatibility with their subsystems.

## Test and Build Signals
Configuration validation should verify that `B43` can be module-built as `b43`, that selected bus options produce the expected `CONFIG_B43_BCMA`/`CONFIG_B43_SSB` branches, and that optional objects appear or disappear in the B43 Makefile according to selected PHY, SDIO, LED, and debug options.
