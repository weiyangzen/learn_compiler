# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/iwl-nvm-parse.c

## Purpose
`iwl-nvm-parse.c` converts Intel NVM data from OTP/external files, firmware `NVM_GET_INFO`, and MEI/CSME into `struct iwl_nvm_data`, cfg80211 supported-band tables, and regulatory domains. It also handles MAC address extraction, radio/SKU capability parsing, channel flag conversion, external NVM file loading, and NVM-specific hardware workarounds.

## Important APIs/Data Structures
- Public entry points: `iwl_parse_nvm_data()`, `iwl_parse_mei_nvm_data()`, `iwl_get_nvm()`, `iwl_parse_nvm_mcc_info()`, `iwl_read_external_nvm()`, `iwl_nvm_fixups()`, `iwl_reinit_cab()`, and KUnit-visible `iwl_nvm_get_regdom_bw_flags()`.
- Static channel maps cover legacy, extended, and UHB/6 GHz NVM layouts.
- Static rate table `iwl_cfg80211_rates` seeds 2.4/5/6 GHz band rates.
- Capability builders fill HT, VHT, HE, EHT, and HE 6 GHz capability structures based on NVM SKU bits, firmware capabilities, RF chains, device family, module parameters, FIPS state, PCIe link speed, bandwidth limits, and reduced capability SKU flags.
- Regulatory helpers normalize multiple firmware regulatory capability versions into `struct iwl_reg_capa`.

## Control Flow
The parse paths allocate a flexible `iwl_nvm_data` sized for the expected channel map, read version/SKU/radio/MAC fields, mask TX/RX chains, set LAR flags, then call `iwl_init_sbands()`. `iwl_init_sbands()` builds a linear channel array with `iwl_init_channel_map()`, partitions it into cfg80211 bands with `iwl_init_sband_channels()`, and attaches HT/VHT/HE/EHT capabilities as allowed. `iwl_get_nvm()` sends `NVM_GET_INFO`, validates response size for v3/v4, parses firmware-provided sections, and frees the response. MCC parsing walks firmware channel flags, merges adjacent compatible channels into regulatory rules, queries ETSI WMM when requested, and inserts a dummy unusable rule if firmware reports no valid channels.

## Dependencies
It depends on Linux firmware loading, cfg80211/mac80211 data structures, FIPS state, Ethernet address validation, PCI constants, iwl firmware APIs, CSR/PRPH/IO helpers, module parameters, and MEI NVM structures.

## Integration Points
The output `iwl_nvm_data` is consumed by op-mode/mac80211 registration and regulatory updates. External NVM loading feeds transport/op-mode NVM section arrays. MEI parsing allows host startup while CSME owns the NIC. MCC parsing integrates with cfg80211 regulatory core.

## Risks
NVM formats differ in endian, offsets, section sizes, and channel flag width; wrong format selection can mis-advertise channels or capabilities. MAC address extraction has multiple fallbacks and must reject invalid or reserved values. Capability advertisement is sensitive to module parameters, FIPS restrictions, hardware family, and firmware API version. External NVM parsing must prevent oversized or truncated sections. Regulatory mistakes can violate country constraints or disable valid operation.

## Test/Build Signals
Build signals include firmware API structure compatibility and KUnit export for `iwl_nvm_get_regdom_bw_flags()`. Runtime signals include successful MAC logging, expected channel counts, no "used only X of Y channels" errors, valid cfg80211 regdomains, successful external NVM load, and correct behavior under LAR, RF-kill, FIPS, and module-parameter combinations.
