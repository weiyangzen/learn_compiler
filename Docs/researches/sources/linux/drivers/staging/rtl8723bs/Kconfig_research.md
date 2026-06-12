# Research: sources/linux/drivers/staging/rtl8723bs/Kconfig

## Purpose
Defines the build option for the Realtek RTL8723BS SDIO wireless LAN staging driver.

## Important APIs/Data Structures
`config RTL8723BS` is a tristate option depending on `WLAN`, `MMC`, `CFG80211`, and `m`, and selecting AES, ARC4, and crypto utility libraries.

## Control Flow
The explicit `depends on m` restricts the driver to module builds. Enabling the option builds the `r8723bs` module.

## Dependencies
Depends on wireless networking, SDIO/MMC, cfg80211, and selected crypto helpers used by the driver.

## Integration Points
Feeds the rtl8723bs Makefile, which links many core, HAL, and OS-dependent objects into `r8723bs.o`.

## Risks
The driver cannot be built in due to `depends on m`. As a staging driver, it carries larger integration risk than mature mac80211 drivers.

## Test/Build Signals
`CONFIG_RTL8723BS=m` should compile `r8723bs.ko`; built-in selection should not be offered.
