# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/iwl-drv.h

## Purpose
This header exposes common iwlwifi driver-core declarations, firmware-name helper APIs, RF configuration bit extraction macros, symbol export policy, and KUnit visibility helpers.

## Important APIs/Data Structures
Important macros include `DRV_NAME`, `NVM_RF_CFG_*` and `EXT_NVM_RF_CFG_*` field extractors for legacy and extended RF config words, `IWL_EXPORT_SYMBOL`, `EXPORT_SYMBOL_IF_IWLWIFI_KUNIT`, `VISIBLE_IF_IWLWIFI_KUNIT`, `IWL_MAX_INIT_RETRY`, and `FW_NAME_PRE_BUFSIZE`.

It forward-declares `struct iwl_drv`, `struct iwl_trans`, and `struct iwl_rf_cfg`. Public functions are `iwl_drv_start`, `iwl_drv_stop`, `iwl_drv_is_wifi7_supported`, and `iwl_drv_get_fwname_pre`.

## Control Flow
The header has compile-time control flow for symbol export behavior. Built-in namespace exports are enabled for normal modular users, while KUnit helpers change between exported/visible and static depending on `CONFIG_IWLWIFI_KUNIT_TESTS`.

## Dependencies
It depends on Linux export/module/KUnit symbols through included users, and on iwlwifi transport/config structures referenced by function declarations. `IWL_EXPORT_SYMBOL` uses the `IWLWIFI` namespace when exporting GPL symbols.

## Integration Points
Transport probe/removal code includes this header to start and stop the common driver. Firmware loader and configuration code use the firmware-prefix helper declaration. Other iwlwifi compilation units use `IWL_EXPORT_SYMBOL` for intra-driver module exports.

## Risks
RF field extraction macros are bit-layout contracts for NVM data. Export namespace behavior affects module linkage; changing `IWL_EXPORT_SYMBOL` can break split op-mode builds. `FW_NAME_PRE_BUFSIZE` must stay large enough for generated firmware prefixes.

## Test/Build Signals
Build modular and built-in iwlwifi configurations, plus KUnit tests. Validate RF extraction macros on known NVM words, firmware prefix buffer sizing, and symbol availability for op-mode modules.
