# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mvm/link.c

## Purpose

This file implements firmware link-context management for MVM, especially the newer MAC configuration group link API. It adds, modifies, deactivates, removes, and initializes per-link state, translating mac80211 `ieee80211_bss_conf` and MVM link metadata into `LINK_CONFIG_CMD` payloads.

## Important APIs/Data Structures

- Public entry points are `iwl_mvm_set_link_fw_id()`, `iwl_mvm_add_link()`, `iwl_mvm_link_changed()`, `iwl_mvm_remove_link()`, `iwl_mvm_disable_link()`, and `iwl_mvm_init_link()`.
- The main firmware payload is `struct iwl_link_config_cmd`, sent to `WIDE_ID(MAC_CONF_GROUP, LINK_CONFIG_CMD)` with add/modify/remove actions.
- Per-link driver state is `struct iwl_mvm_vif_link_info`, including `fw_link_id`, `phy_ctxt`, `active`, `listen_lmac`, queue parameters, `csa_block_tx`, `he_ru_2mhz_block`, and station IDs.
- mac80211 inputs include `struct ieee80211_vif`, `struct ieee80211_bss_conf`, HE/EHT flags, BSS color, QoS parameters, beacon interval, DTIM period, MLO link ID, and channel context.

## Control Flow

- `iwl_mvm_add_link()` assigns a firmware link ID, disables Smart FIFO as needed for multiple MAC/link binding, fills basic link identity/address/PHY fields, handles IBSS BSSID, version-gates `listen_lmac`, and sends add.
- `iwl_mvm_link_changed()` validates link state, handles active/deactive transitions, stops session protection and CSA TX block on station deactivation, fills PHY/MAC/address/rate/protection/QoS/timing fields, gates HE and EHT programming, sets BSS color/flags/puncturing/nontransmitted BSSID fields, sends modify, and updates `link_info->active` on success.
- `iwl_mvm_remove_link()` sends remove, invalidates the firmware link ID locally, and re-enables Smart FIFO state if possible.
- `iwl_mvm_disable_link()` performs the common deactivate-then-remove sequence.
- `iwl_mvm_init_link()` initializes station IDs to invalid and resets SMPS requests to automatic.

## Dependencies

- MVM MAC context helpers from `mac-ctxt.c` for basic rates, protection flags, QoS, and MU-EDCA parameters.
- Time-event/session protection handling through `iwl_mvm_stop_session_protection()`.
- Smart FIFO update logic through `iwl_mvm_sf_update()`.
- Firmware command version lookup and command send helpers.
- mac80211 link configuration, RCU channel context access, HE/EHT capability structures, and MLO link semantics.

## Integration Points

- The file bridges mac80211 link changes into firmware link contexts, used by MLD-aware interface setup and link activation flows.
- PHY context ownership is integrated by programming `phy_id` from `link_info->phy_ctxt`, or `FW_CTXT_INVALID` before activation.
- CSA and station TX blocking flows integrate through `csa_block_tx` and session protection cleanup on deactivation.
- Smart FIFO constraints are enforced around link addition/removal because firmware forbids SF in some multi-binding states.

## Risks

- Link IDs are currently defaulted to the parent MAC ID; future multi-link assumptions could break if firmware requires distinct IDs.
- Active-state transitions assume `phy_ctxt` is valid for already-active links but tolerate removal before activation; caller ordering matters.
- Firmware command version checks alter `flags_mask`, `listen_lmac`, EHT puncturing, and PHY command interactions, so older firmware can miss newer fields.
- RCU channel context reads in EHT handling must not outlive the read-side critical section.
- Invalidating `fw_link_id` before remove command success may complicate retry/error handling if firmware removal fails.

## Test/Build Signals

- Build signal: requires MAC_CONF link command definitions and shared MVM helper declarations.
- Add/modify tests should verify command fields for station, AP, and IBSS links, including rates, QoS, protection, DTIM, BSS color, and nontransmitted BSSID.
- Transition tests should cover activate, duplicate activate/deactivate warnings, deactivate with CSA TX block, remove-before-activate, and disable-link sequencing.
- Version tests should exercise command versions below 2, below 6, and newer EHT/puncturing conditions.
