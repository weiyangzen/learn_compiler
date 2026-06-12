# Research: sources/linux/drivers/net/wireless/ti/wl18xx/Kconfig

## Purpose
Adds the kernel configuration entry for building TI WiLink 8 (`wl18xx`) support.

## Important APIs and Data Structures
- Defines `config WL18XX` as a tristate option named "TI wl18xx support".
- Declares dependency on `MAC80211`.
- Selects `WLCORE`, making the common TI WLAN core available when wl18xx is enabled.

## Control Flow
Kconfig has declarative build flow: selecting `WL18XX` causes Kbuild to include the wl18xx module and ensure wlcore is selected. The help text describes WiLink 8 chipset support.

## Dependencies
- Depends on the mac80211 stack.
- Selects the shared wlcore driver, which itself selects firmware loader support.

## Integration Points
The symbol is consumed by `wl18xx/Makefile` as `obj-$(CONFIG_WL18XX) += wl18xx.o`. It integrates wl18xx as a hardware-specific module layered on wlcore.

## Risks
- Missing bus dependencies are intentional because bus transports are selected through wlcore SPI/SDIO options; adding incorrect bus constraints here could hide valid builds.
- If `WLCORE` semantics change, the `select` relationship must still ensure lower-driver/common-core compatibility.

## Test/Build Signals
- `make menuconfig` should expose the option under the wireless TI driver subtree.
- `CONFIG_WL18XX=m` or `y` should build `wl18xx.o` and select/build wlcore.
