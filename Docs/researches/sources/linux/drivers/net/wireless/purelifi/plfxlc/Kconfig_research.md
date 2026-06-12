# Research: sources/linux/drivers/net/wireless/purelifi/plfxlc/Kconfig

## Purpose
This Kconfig file defines the PLFXLC driver option for pureLiFi X, XL, and XC USB wireless adapters. It describes a LiFi device family that uses an 802.11 OFDM PHY over light and integrates with Linux cfg80211/mac80211.

## Important APIs/Data Structures
The symbol is `PLFXLC`, a tristate prompt `"pureLiFi X, XL, XC device support"`. It depends on `CFG80211`, `MAC80211`, and `USB`, and can be built as module `plfxlc`.

## Control Flow
When selected as built-in or module, Kbuild uses `plfxlc/Makefile` to compile the driver objects. If dependencies are missing, the prompt is unavailable.

## Dependencies
The declared dependencies match the implementation: `mac.c` registers mac80211 operations, `usb.c` registers a USB driver and URBs, and firmware loading depends on standard kernel firmware APIs even though `FW_LOADER` is not explicitly selected here.

## Integration Points
This symbol is sourced by the pureLiFi vendor Kconfig and consumed by both `purelifi/Makefile` and `purelifi/plfxlc/Makefile`. It determines whether `chip.o`, `firmware.o`, `usb.o`, and `mac.o` are linked into `plfxlc`.

## Risks
Missing implicit dependencies can surface as compile or runtime firmware-loading failures if broader wireless configuration changes. The help text claims common authentication/encryption support, but the actual security behavior is delegated to mac80211 and firmware.

## Test/Build Signals
Configuration should allow `PLFXLC=m` only when USB, CFG80211, and MAC80211 are present. A module build should emit `plfxlc.ko`; a built-in build should link PLFXLC objects into the kernel image.
