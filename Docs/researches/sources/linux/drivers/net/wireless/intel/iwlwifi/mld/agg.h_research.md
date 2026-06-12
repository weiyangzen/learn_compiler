# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/agg.h

## Purpose
This header defines the MLD aggregation/reorder data structures and public function prototypes used by RX, station, and firmware-notification paths.

## Important APIs/data structures
`struct iwl_mld_reorder_buffer` tracks head sequence number, stored frame count, RX queue, and validity. `struct iwl_mld_reorder_buf_entry` stores an skb list for one sequence number, including A-MSDU subframes. `struct iwl_mld_baid_data` stores BAID metadata, station mask, TID, buffer sizing, timeout timer, RCU linkage, and flexible reorder entries. `struct iwl_mld_delba_data` is RX queue sync payload. `enum iwl_mld_reorder_result` tells callers whether to pass, buffer, or drop an skb.

## Control flow
The header itself has no executable flow. It declares lifecycle operations for BA sessions, the per-packet reorder decision point, firmware release notification handlers, DELBA queue sync handling, and BAID station-mask update.

## Dependencies
It includes `mld.h` for driver state and `fw/api/rx.h` for RX firmware structures. It depends on Linux skb queues, timers, RCU, and mac80211 station types through included headers.

## Integration points
Consumers include RX code that calls `iwl_mld_reorder()`, aggregation control paths that call start/stop, firmware notification dispatch that calls release handlers, and station/MLO code that updates BAID mappings.

## Risks
The flexible-array layout and cacheline alignment must match allocation math in `agg.c`. The RCU pointer stored in `iwl_mld_baid_data::rcu_ptr` requires precise teardown. Any change to `enum iwl_mld_reorder_result` semantics must be reflected in RX callers to avoid leaks or double frees.

## Test/build signals
Build signals include sparse tolerance of the alignment construct and successful users of all prototypes. Runtime signals are correct reorder results under aggregation tests and clean DELBA/RX queue synchronization.
