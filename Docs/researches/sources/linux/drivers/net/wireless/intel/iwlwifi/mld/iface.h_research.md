# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/iface.h

## Purpose
This header defines the MLD per-interface private state and public interface-management APIs. It also documents EMLSR block and exit reasons and provides helpers for converting between mac80211 VIF objects and MLD private objects.

## Important APIs/data structures
- `enum iwl_mld_cca_40mhz_wa_status` tracks the CCA workaround state machine.
- `enum iwl_mld_emlsr_blocked` and `enum iwl_mld_emlsr_exit` encode EMLSR block and exit reasons.
- `struct iwl_mld_emlsr` stores selected links, primary link, block state, exit history, and delayed works.
- `struct iwl_mld_vif` stores restart-cleaned VIF state, stable back pointers, default and MLO links, WoWLAN/debugfs state, ROC state, aux STA, and deferred MLO scan work.
- Inline helpers convert between `ieee80211_vif` and `iwl_mld_vif` and dereference link pointers.

## Control flow
The header does not implement major runtime flow, but its structure groups fields into restart-cleared and restart-persistent sections. `for_each_mld_vif_valid_link()` iterates valid RCU link pointers under the wiphy lock. Prototypes expose VIF add/remove, MAC firmware action, association handling, notification handlers, and BSS VIF lookup.

## Dependencies
It depends on mac80211, `link.h`, session protection, D3 state, and firmware time-event APIs. Many users require `struct iwl_mld` from `mld.h`.

## Integration points
`iface.c`, `link.c`, `key.c`, `low_latency.c`, and `mac80211.c` all use `struct iwl_mld_vif` and the conversion helpers. EMLSR state is shared with MLO logic outside this file and with mac80211 driver flags.

## Risks
RCU link pointers require correct `wiphy` locking or RCU protection. The restart cleanup grouping is central; adding fields to the wrong group can either leak stale firmware state across restart or discard state that should survive. `iwl_mld_vif_fw_id_valid()` only checks bounds, not that the ID is mapped.

## Test/build signals
Build coverage should catch missing struct definitions and field users. Runtime restart tests should verify VIF fields in `zeroed_on_hw_restart` reset, persistent fields remain valid, and EMLSR delayed works are canceled or initialized correctly.
