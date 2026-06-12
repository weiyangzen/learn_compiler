# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192c/fw_common.h

## Purpose

`fw_common.h` defines the shared firmware constants, chip-version helper macros, H2C parameter setters, page-size helpers, and firmware command API for RTL8192C/8188C-family drivers.

## Important APIs/Data Structures

Constants include firmware size/address/page/polling values, `NORMAL_CHIP`, and `H2C_92C_KEEP_ALIVE_CTRL`. Macros classify firmware headers and chip versions, including RF type, normal/test chip, 92C serial, UMC vendor, and cut version. H2C setters write command payload bytes for power mode, join-BSS report, and reserved-page locations. Public prototypes cover firmware download, H2C fill, firmware reset, power mode, reserved pages, join-BSS report, async USB write, and P2P PS offload.

## Control Flow

The header has no runtime control flow. Its macros become branch predicates inside `fw_common.c`, especially for firmware header detection, version-specific download behavior, and command payload construction.

## Dependencies

It depends on kernel bit macros and endian helpers such as `le16_to_cpu()`. Consumers must provide definitions for chip-version bits such as `CHIP_VER_B` and `CHIP_92C_BITMASK` through included chip definition headers.

## Integration Points

`fw_common.c` implements these declarations. `dm_common.h` includes this header, so dynamic-management users can also reach firmware command definitions. Chip-specific drivers use these APIs after their firmware request callbacks populate `rtlhal->pfirmware`.

## Risks

The chip-version macros are compact and rely on exact bit definitions from sibling headers. A wrong version test changes firmware download mode and feature gating. H2C payload setters are raw byte writes with no length checking, so callers must pass correctly sized buffers.

## Test/Build Signals

Compilation validates macro dependencies and function prototype visibility. Runtime validation includes correct firmware header recognition, successful firmware download on supported chip versions, and correct H2C command behavior for power save, reserved pages, join reports, and P2P offload.
