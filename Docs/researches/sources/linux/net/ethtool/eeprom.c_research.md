# Research: sources/linux/net/ethtool/eeprom.c

## Purpose
This file implements ethtool netlink module EEPROM page reads. It supports modern page-based callbacks, SFP bus reads, and fallback to legacy module EEPROM APIs.

## Important APIs and Data Structures
The request structure `eeprom_req_info` stores offset, length, page, bank, and I2C address. `eeprom_reply_data` stores returned length and allocated data. Public objects are `ethnl_module_eeprom_request_ops` and `ethnl_module_eeprom_get_policy`. Important helpers include `fallback_set_params()`, `eeprom_fallback()`, `get_module_eeprom_by_page()`, `eeprom_parse_request()`, and `eeprom_cleanup_data()`.

## Control Flow
Request parsing requires offset, length, page, and I2C address; it enforces half-page/page boundary rules and optional bank. Prepare allocates a buffer, calls `ethnl_ops_begin()`, then tries `sfp_get_module_eeprom_by_page()` if an SFP bus exists or driver `get_module_eeprom_by_page()` otherwise. If unsupported, it falls back to legacy `ETHTOOL_GMODULEINFO` plus `ETHTOOL_GMODULEEEPROM` offset translation. Reply filling emits the returned data blob and cleanup frees it.

## Dependencies
The file depends on `linux/ethtool.h`, `linux/sfp.h`, shared module info/eeprom call wrappers from `common.h`, netlink request helpers, SFP bus APIs, and driver ethtool callbacks. It also checks `dev->ethtool->module_fw_flash_in_progress` to block reads during firmware flashing.

## Integration Points
This is the netlink EEPROM read path used by module diagnostics and CMIS-aware tools. It integrates with SFP infrastructure when present and with legacy drivers that have not implemented page-based access.

## Risks
Bounds and page-crossing rules protect ambiguous module memory access; changing them can break ABI expectations or device safety. Fallback offset translation differs for SFF-8472 address `0x51`. Allocated reply data must be freed on all paths. Firmware flashing exclusion avoids conflicting EEPROM access.

## Test and Build Signals
Runtime signals include successful reads from page 0 and high pages, extack errors for cross-boundary requests, fallback working on legacy drivers, and `-EBUSY` while module firmware flashing is in progress.
