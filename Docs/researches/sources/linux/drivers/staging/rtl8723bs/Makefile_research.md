# Research: sources/linux/drivers/staging/rtl8723bs/Makefile

## Purpose
Builds the RTL8723BS SDIO wireless driver module from core, HAL, and OS abstraction objects.

## Important APIs/Data Structures
`r8723bs-y` lists all constituent objects, including AP mode, Bluetooth coexistence, command, MLME, RX/TX, security, station management, SDIO HAL, firmware image tables, cfg80211 glue, and Linux SDIO ops. `obj-$(CONFIG_RTL8723BS) := r8723bs.o` creates the module.

## Control Flow
Kbuild compiles every listed object into the single `r8723bs` module when the config is enabled and adds include paths for local `include` and `hal` directories.

## Dependencies
Relies on Kconfig for cfg80211/MMC/crypto dependencies and on local Realtek headers.

## Integration Points
Connects the two listed source files in this work item, `core/rtw_ap.o` and `core/rtw_btcoex.o`, to the larger driver.

## Risks
Large monolithic object lists make dependency drift easy. Include flags expose broad local header state to all objects, increasing coupling.

## Test/Build Signals
An enabled module build should compile all `r8723bs-y` objects and link `r8723bs.ko` with the expected local include paths.
