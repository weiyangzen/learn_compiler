# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/iwl-nvm-parse.h

## Purpose
`iwl-nvm-parse.h` declares the public NVM parsing and regulatory interfaces used by iwlwifi op-mode and transport code. It also defines shared channel/regulatory flag contracts for converting firmware/NVM data into cfg80211 state.

## Important APIs/Data Structures
- `enum iwl_nvm_sbands_flags` passes LAR and "no wide 5 GHz" modifiers into supported-band construction.
- `struct iwl_reg_capa` is the normalized representation of regulatory domain-wide width and 11ax/11be constraints.
- `enum iwl_nvm_channel_flags` defines per-channel NVM validity, IR, DFS, width, indoor, GO-concurrent, 6 GHz VLP/AFC, and activity flags.
- Declares parse/read APIs: `iwl_parse_nvm_data()`, `iwl_parse_nvm_mcc_info()`, `iwl_read_external_nvm()`, `iwl_nvm_fixups()`, `iwl_get_nvm()`, `iwl_parse_mei_nvm_data()`, and `iwl_reinit_cab()`.
- `struct iwl_nvm_section` stores a saved NVM section pointer and length.

## Control Flow
This header does not implement core flow. It describes allocation ownership: parse functions return newly allocated data or regdomains, and external NVM loading fills caller-provided section slots.

## Dependencies
It includes cfg80211 types, `iwl-nvm-utils.h` for `struct iwl_nvm_data`, and `mei/iwl-mei.h` for CSME-provided NVM. The implementation also relies on firmware and transport types referenced here.

## Integration Points
Op-mode startup uses these declarations to obtain NVM data and advertised bands. Regulatory update code uses `iwl_parse_nvm_mcc_info()`. MEI integration uses `iwl_parse_mei_nvm_data()` when CSME supplies NVM before host ownership.

## Risks
The channel flag enum is a firmware/NVM ABI mirror; bit changes must stay synchronized with firmware definitions. Consumers must free returned allocations correctly and must not assume all parse paths use the same NVM format or channel count. KUnit visibility for `iwl_nvm_get_regdom_bw_flags()` exists only under `CONFIG_IWLWIFI_KUNIT_TESTS`.

## Test/Build Signals
Build validates consumers against declared firmware-facing structures. Runtime signals are successful supported-band registration, MCC regulatory updates, external NVM section loading, and reinitialization of capabilities when antenna masks change.
