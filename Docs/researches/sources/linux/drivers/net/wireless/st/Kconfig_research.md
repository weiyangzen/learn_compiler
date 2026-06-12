# Research: sources/linux/drivers/net/wireless/st/Kconfig

## Purpose
This Kconfig file introduces the STMicroelectronics wireless vendor menu and conditionally includes the CW1200 driver configuration.

## Important APIs/data structures
The main symbol is `WLAN_VENDOR_ST`, a boolean menu gate defaulting to `y`. It does not directly select driver objects; it controls whether the configuration UI exposes ST wireless device options. The nested source statement includes `drivers/net/wireless/st/cw1200/Kconfig`.

## Control flow
Kconfig processing defines `WLAN_VENDOR_ST`, presents the vendor prompt, and enters the guarded block only when the symbol is enabled. Inside that block it sources the CW1200 Kconfig. If the user disables the vendor gate, the CW1200 prompts are skipped even if their source file exists.

## Dependencies
The file depends only on the kernel Kconfig language and the relative CW1200 Kconfig path. Feature dependencies for mac80211, cfg80211, MMC, or SPI are not declared here; they live in the sourced CW1200 file.

## Integration points
It is intended to be sourced by the higher-level wireless Kconfig tree. The `WLAN_VENDOR_ST` symbol gates the build options that ultimately drive the Makefile symbol `CONFIG_CW1200`.

## Risks
Moving or renaming the CW1200 Kconfig requires updating the source path here. Since the symbol defaults to `y`, the vendor menu remains visible unless explicitly disabled, matching common wireless vendor gating patterns.

## Test/build signals
Configuration signals are visibility of "STMicroelectronics devices" and, when enabled, CW1200 submenu prompts. Build signals appear indirectly through `CONFIG_CW1200`, `CONFIG_CW1200_WLAN_SDIO`, and `CONFIG_CW1200_WLAN_SPI` emitted from the sourced file.
