# Research: sources/linux/drivers/staging/rtl8723bs/include/HalVerDef.h

## Purpose
This header defines the compact chip-version description used by the RTL8723BS HAL. It names supported IC, chip type, cut version, vendor, ROM version, and helper predicates for feature or workaround decisions.

## Important APIs and Data Structures
The core type is `struct hal_version`, with `ICType`, `ChipType`, `CUTVersion`, `VendorType`, and `ROMVer`. Enums define `CHIP_8723B`, `TEST_CHIP`, `NORMAL_CHIP`, `FPGA`, cuts `A_CUT_VERSION` through `K_CUT_VERSION`, and vendors `CHIP_VENDOR_TSMC`, `CHIP_VENDOR_UMC`, and `CHIP_VENDOR_SMIC`. Getter macros include `GET_CVID_IC_TYPE()`, `GET_CVID_CHIP_TYPE()`, `GET_CVID_MANUFACTUER()`, `GET_CVID_CUT_VERSION()`, and `GET_CVID_ROM_VERSION()`. Predicate macros include `IS_TEST_CHIP()`, `IS_NORMAL_CHIP()`, cut checks, and vendor checks.

## Control Flow
The header has no executable flow. `ReadChipVersion8723B()` in `rtl8723b_hal_init.c` populates `struct hal_version` from `REG_SYS_CFG`, `REG_GPIO_OUTSTS`, and multi-function registers, then stores it in `hal_com_data.VersionID`. Later code branches on macros such as `IS_NORMAL_CHIP()`.

## Dependencies
The header relies on `u8` and `ROM_VERSION_MASK` being visible through included driver headers. It is included by `hal_com.h`, which makes the version type available to `hal_data.h` and HAL implementation files.

## Integration Points
`rtl8723b_hal_init.c` fills and consumes chip version data for firmware/chip logging and ARFR setup. `hal_data.h` stores the version in `struct hal_com_data`, making it available throughout PHY, RF, SDIO, and descriptor code.

## Risks
Version predicates are simple equality checks, so unsupported future cuts default to false for cut-specific workarounds. A wrong `ROM_VERSION_MASK` definition from outside this header would corrupt ROM version extraction. The macro name `GET_CVID_MANUFACTUER` is misspelled but used consistently here.

## Test and Build Signals
Build signals include `struct hal_version` visible wherever `hal_com_data` is defined. Runtime signals include chip dumps showing RTL8723B normal/test chip, correct vendor/cut detection, regulator mode parsing in `ReadChipVersion8723B()`, and correct chip-specific branches such as ARFR table selection.
