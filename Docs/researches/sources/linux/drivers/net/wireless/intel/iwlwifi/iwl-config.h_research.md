# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/iwl-config.h

## Purpose
This header defines iwlwifi device-family, MAC, RF, EEPROM, thermal, firmware, antenna, and PCI matching configuration contracts. It is the central static configuration interface used to identify hardware and choose firmware names, capabilities, and per-family parameters.

## Important APIs/Data Structures
Key enums are `enum iwl_device_family`, `enum iwl_led_mode`, `enum iwl_nvm_type`, and `enum iwl_mac_cfg_ltr_delay`. Important structures are `struct iwl_family_base_params`, `struct iwl_ht_params`, `struct iwl_tt_params`, `struct iwl_eeprom_params`, `struct iwl_pwr_tx_backoff`, `struct iwl_mac_cfg`, `struct iwl_rf_cfg`, and `struct iwl_dev_info`.

Important helpers/macros include antenna masks `ANT_A/B/C`, `num_of_ant`, firmware module-name macros `IWL_FW_AND_PNVM` and `IWL_CORE_FW`, firmware API conversion helpers `iwl_api_is_core_number`, `iwl_api_to_core`, `FW_API_FMT`, `FW_API_ARG`, subdevice extraction macros, RF/MAC type constants, and the declaration of `iwl_pci_find_dev_info`.

## Control Flow
This header contributes inline conversion and counting logic only. The broader flow is: PCI probing reads device/subdevice/RF identifiers, `iwl_pci_find_dev_info` chooses an `iwl_dev_info`, transport and firmware loader use `iwl_mac_cfg` and `iwl_rf_cfg`, and feature code consumes the chosen capabilities and limits.

## Dependencies
It includes Linux network, IEEE80211, nl80211, module, and PCI ID headers, plus `iwl-csr.h` and `iwl-drv.h`. Many extern declarations are conditionally visible based on op-mode Kconfig symbols such as `CONFIG_IWLDVM`, `CONFIG_IWLMVM`, and `CONFIG_IWLMLD`.

## Integration Points
`iwl-drv.c` uses these structures to build firmware filenames and API ranges. Transport and op modes use family/RF parameters for NVM type, queue/RBD sizes, firmware memory limits, thermal policy, checksum features, bandwidth limits, antenna masks, and EHT/UHB capability flags. PCI ID tables and KUnit tests consume the `iwl_dev_info` declarations.

## Risks
Configuration fields are cross-cutting: a wrong device family, firmware API range, RF type, antenna mask, or NVM type can select incompatible firmware or expose unsupported features. API-core conversion is filename-sensitive. Conditional externs must match the objects built for each op-mode configuration.

## Test/Build Signals
Build with DVM, MVM, MLD, and KUnit configurations. Tests should cover `num_of_ant`, API/core conversion, PCI device matching by subdevice/RF/CDB/bandwidth/discrete flags, firmware prefix generation users, and feature selection for old, AX, BE, and newer device families.
