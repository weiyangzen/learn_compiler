# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192cu/def.h

## Purpose
This header adds RTL8192CU-specific chip identity bits and helper macros on top of the RTL8192CE definition set. It is a small compatibility layer for USB RTL8192C/RTL8188C variant detection.

## Important APIs/Data Structures
The header includes `../rtl8192ce/def.h` and defines `NORMAL_CHIP`, `CHIP_VENDOR_UMC`, `CHIP_VENDOR_UMC_B_CUT`, `IS_92C_1T2R`, `IS_VENDOR_UMC`, `CHIP_BONDING_92C_1T2R`, and `CHIP_BONDING_IDENTIFIER`. These macros interpret chip-version words and HPON bonding identifiers.

## Control Flow
There is no executable flow. Runtime chip detection code reads hardware registers, builds a version bitmask, and uses these macros to branch on normal/test chip, vendor, cut, and 1T2R bonding state.

## Dependencies
The file depends directly on RTL8192CE definitions for shared version bits and on Linux `BIT` macros from included context. Consumers include the USB MAC, hardware, PHY, RF, DM, TRX, and SW files.

## Integration Points
`mac.c` uses the macros while constructing `rtlhal->version` and choosing `rtlphy->rf_type`. `hw.c`, `phy.c`, `rf.c`, and `sw.c` use the same version predicates for table selection, power initialization, firmware filename selection, and chip-specific register workarounds.

## Risks
Version-bit aliases must remain consistent with the shared CE definitions. A wrong chip/bonding interpretation can select the wrong RF path count, firmware image, high-power table, or register workaround.

## Test/Build Signals
Compile coverage should include all RTL8192CU objects. Runtime signals are correct chip-version logging, correct firmware file selection for UMC A/B and TSMC variants, and expected RF type detection for 1T1R, 1T2R, and 2T2R devices.
