# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/iwl-nvm-utils.h

## Purpose
`iwl-nvm-utils.h` defines `struct iwl_nvm_data`, the central parsed-NVM state object, and declares helper functions that initialize band channels and HT capabilities.

## Important APIs/Data Structures
- `struct iwl_nvm_data` stores MAC address counts, calibration values, SKU capabilities for 2.4/5 GHz and 11n/11ac/11ax/11be, radio configuration, valid antenna masks, NVM version, LAR and VHT160 flags, supported-band structures, per-iftype HE/EHT data for low/high/UHB bands, and a flexible channel array.
- `iwl_init_sband_channels()` and `iwl_init_ht_hw_capab()` are the exported helper declarations.

## Control Flow
The header has no runtime control flow. Its flexible-array layout requires callers to allocate enough trailing `struct ieee80211_channel` entries for the selected NVM/channel map.

## Dependencies
It depends on Linux types, Ethernet address size, cfg80211/mac80211 band structures, and `iwl-trans.h` for transport/config context.

## Integration Points
All NVM parse paths allocate and fill `iwl_nvm_data`; mac80211 registration consumes `bands[]`, `channels[]`, and capability fields. MEI NVM parsing, firmware `NVM_GET_INFO`, and legacy/external NVM parsing converge on this structure.

## Risks
Because the structure owns both data and embedded mac80211 pointers into `channels[]` and `iftd`, lifetime must cover all wireless registration use. Incorrect flexible allocation size can overrun channels. SKU booleans are used to gate advertised capabilities, so stale or inconsistent values affect user-visible hardware support.

## Test/Build Signals
Build catches structural references from NVM parser and op-mode code. Runtime signals include successful allocation/free of parsed NVM, valid `hw_addr`, nonzero supported channels for enabled bands, and coherent HT/VHT/HE/EHT advertisements.
