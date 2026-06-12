# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_vlan_mode.c

## Purpose
`ice_vlan_mode.c` detects, configures, caches, and reports device VLAN mode. It chooses between Single VLAN Mode (SVM) and Double VLAN Mode (DVM/QinQ), updates required switch recipes for DVM, and performs post-DDP-download setup on all PFs.

## Important APIs/Data Structures
Public APIs are `ice_is_dvm_ena`, `ice_set_vlan_mode`, and `ice_post_pkg_dwnld_vlan_mode_cfg`. Internal AQ helpers include `ice_aq_get_vlan_mode` and `ice_aq_set_vlan_mode`. Capability helpers include `ice_pkg_get_supported_vlan_mode`, `ice_pkg_supports_dvm`, `ice_fw_supports_dvm`, and `ice_is_dvm_supported`. `ice_dvm_dflt_recipes` describes recipe lookup-index changes needed for VLAN and promiscuous VLAN recipes in DVM.

## Control Flow
After package download under the global config flow, `ice_set_vlan_mode` checks DDP and firmware support. If unsupported, it leaves SVM. If supported, it attempts `ice_set_dvm`: set AQ VLAN parameters, update default switch recipes, set port parameters for DVM, and install DVM boost entries. If DVM setup fails, it falls back to `ice_set_svm`. Later `ice_post_pkg_dwnld_vlan_mode_cfg` caches the actual FW VLAN mode in `hw->dvm_ena`, changes protocol IDs for DVM, or prints an actionable QinQ unsupported message.

## Dependencies
The file includes `ice_common.h` and uses package section upload, Admin Queue VLAN mode commands, switch recipe update helpers, port parameter AQ calls, DVM boost entry programming, bitmap conversion, and hardware debug logging.

## Integration Points
All VLAN op dispatch uses `ice_is_dvm_ena` to choose inner versus outer VLAN behavior. VF and PF VLAN setup, generic VSI VLAN library code, and virtchnl VLAN capability paths depend on the cached mode. DDP/package initialization calls `ice_set_vlan_mode` and post-download configuration.

## Risks
DVM support requires both DDP and firmware support; partial support must not enable QinQ behavior. Recipe update failures fall back to SVM, but callers must use cached mode rather than assumptions. `ice_is_dvm_ena` reads cached `hw->dvm_ena`; using it before post-download cache setup can produce stale/default results.

## Test/Build Signals
Test with DDP/FW combinations that support and do not support DVM. Confirm AQ get/set VLAN mode succeeds, DVM recipe updates apply, SVM fallback works after induced DVM failure, and user-visible messages identify whether DDP, NVM, or both block QinQ. VLAN behavior after PF reset/package reload is the key integration signal.
