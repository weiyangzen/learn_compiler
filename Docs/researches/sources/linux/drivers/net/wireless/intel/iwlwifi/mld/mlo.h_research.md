# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/mlo.h

## Purpose
This header declares the MLD MLO/EMLSR interface used across the MLD driver. It provides inline capability and active-link helpers plus prototypes for EMLSR work items, blockers, retry paths, firmware notification handlers, and link-selection helpers.

## Important APIs/Data Structures
- `iwl_mld_emlsr_active()` checks `IEEE80211_VIF_EML_ACTIVE` as the active EMLSR proxy.
- `iwl_mld_vif_has_emlsr_cap()` gates EMLSR on authorization, station MLD mode, advertised EMLSR capability, and non-CDB hardware.
- `iwl_mld_max_active_links()`, `iwl_mld_count_active_links()`, `iwl_mld_get_primary_link()`, and `iwl_mld_get_other_link()` centralize link-count and link-selection semantics.
- `struct iwl_mld_link_sel_data` is the link selection candidate record shared with KUnit-visible pair-state evaluation.
- The header exports blocker, exit, retry, NAN-block, BT, channel-load, throughput, and temporary non-BSS APIs.

## Control Flow
Consumers use the inline helpers before attempting MLO actions. Blockers and notification handlers are implemented in `mlo.c`; callers add or remove reason bits through the exported APIs. Delayed work callbacks declared here are queued by the implementation and called by wiphy work infrastructure.

## Dependencies
The header includes Linux IEEE 802.11 definitions, mac80211, iwlwifi config/transport types, `iface.h`, and `phy.h`. Its inline helpers access `struct iwl_mld_vif`, transport hardware id fields, active mac80211 link masks, and firmware capability counts.

## Integration Points
This is the public MLO contract for modules such as NAN, ROC, notification handling, PHY/channel-load processing, and interface/link management. KUnit builds also see `iwl_mld_emlsr_pair_state()` for focused validation of pair eligibility.

## Risks
The inline helpers assume callers hold the wiphy lock where required by `lockdep_assert_wiphy()`. `iwl_mld_get_other_link()` warns on unexpected active-link cardinality and falls through to a single-link answer, so callers must not treat it as a general multi-link iterator.

## Test/Build Signals
Header compilation validates that MLO users have access to the needed MLD/mac80211 types. The conditional KUnit prototype is a signal that pair-state policy has direct test hooks.
