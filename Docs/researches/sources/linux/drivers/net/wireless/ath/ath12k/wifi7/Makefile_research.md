# Research: sources/linux/drivers/net/wireless/ath/ath12k/wifi7/Makefile

## Purpose
This Makefile defines the Wi-Fi 7 ath12k module object composition for `CONFIG_ATH12K`.

## Important APIs and Data Structures
- `obj-$(CONFIG_ATH12K) += ath12k_wifi7.o` declares the composite module object.
- `ath12k_wifi7-y` lists core Wi-Fi 7 objects: core, PCI, WMI, MHI, CE, hardware, HAL, datapath RX/TX, monitor, and chip-specific HAL pieces.
- `ath12k_wifi7-$(CONFIG_ATH12K_AHB) += ahb.o` conditionally includes AHB support.

## Control Flow
There is no runtime control flow. Kbuild expands the object lists based on kernel config symbols and links them into `ath12k_wifi7.o`.

## Dependencies
The Makefile depends on Kbuild composite object rules and config symbols `CONFIG_ATH12K` and `CONFIG_ATH12K_AHB`. Listed objects must have matching C files in the Wi-Fi 7 directory.

## Integration Points
The module entry points in `core.c` initialize bus support and datapath architecture hooks. Conditional inclusion of `ahb.o` aligns with the AHB declarations in `ahb.h`.

## Risks
Object ordering matters for link resolution and initialization assumptions. The comment in several C files says exports are temporary until built with the Wi-Fi 7 module; this Makefile is the place that determines whether those objects are linked together. Missing listed files or stale object names cause build failures.

## Test and Build Signals
Build with `CONFIG_ATH12K=m` or `y` to verify all object references resolve. Build with `CONFIG_ATH12K_AHB` enabled and disabled to validate conditional AHB object inclusion.
