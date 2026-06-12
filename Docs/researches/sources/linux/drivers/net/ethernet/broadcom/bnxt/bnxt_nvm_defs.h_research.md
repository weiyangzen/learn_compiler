# Research: sources/linux/drivers/net/ethernet/broadcom/bnxt/bnxt_nvm_defs.h

## Purpose
`bnxt_nvm_defs.h` names Broadcom NVM directory types, directory extension/attribute bits, and package-log field indexes used by firmware update and NVRAM inspection code.

## Important APIs/Data Structures
- `enum bnxt_nvm_directory_type` assigns numeric directory IDs for package logs, update areas, bootcode, VPD, PCIe configuration, APE/KONG/BONO/TANG firmware and patches, PHY firmware, shared/port/function/management configuration, and management logs.
- `BNX_DIR_ORDINAL_FIRST` identifies the first ordinal instance of a directory type.
- `BNX_DIR_EXT_NONE`, `BNX_DIR_EXT_INACTIVE`, and `BNX_DIR_EXT_UPDATE` describe directory-entry extension state.
- `BNX_DIR_ATTR_NONE`, `BNX_DIR_ATTR_NO_CHKSUM`, and `BNX_DIR_ATTR_PROP_STREAM` describe NVM write attributes.
- `enum bnxnvm_pkglog_field_index` names package-log fields such as installed timestamp, package description/version/timestamp/checksum, installed items, and installed mask.

## Control Flow
- This header is declarative and has no executable control flow.
- Runtime code uses these constants to find NVM entries, choose flash targets, parse package-log records, and build NVM modify requests.

## Dependencies
- No external headers are included directly here beyond relying on normal C enum and macro handling.
- Consumers must pair these constants with HWRM NVM request/response structures from firmware HSI definitions.

## Integration Points
- Included by firmware flashing, package information, and NVRAM item helper code in `bnxt_ethtool.c`.
- Directory type values align with firmware and NVM layout contracts; package-log field indexes align with the package-log parser.

## Risks
- Numeric values are firmware ABI. Renumbering or reusing them would target the wrong NVM component.
- Directory attributes affect checksum and stream handling; wrong attributes during writes can make a firmware image unusable.
- Package-log parsing depends on stable field indexes and null-delimited field layout.

## Test/Build Signals
- Build signals are limited to successful inclusion and matching enum names in consumers.
- Runtime signals include successful NVM directory lookup, package version extraction, and firmware flashing to the intended component directory.
