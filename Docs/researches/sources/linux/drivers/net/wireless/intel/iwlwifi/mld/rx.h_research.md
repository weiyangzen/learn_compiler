# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/rx.h

## Purpose

This header declares the MLD RX processing interface and the internal RX queue synchronization payload format.

## Important APIs/Data Structures

- `enum iwl_mld_internal_rxq_notif_type` identifies internal sync notification payloads: empty sync and DELBA notification.
- `struct iwl_mld_internal_rxq_notif` is the packed firmware-echoed payload with type, cookie, alignment padding, and variable payload.
- `struct iwl_mld_rx_queues_sync` stores the wait queue, current cookie, and queue-completion bitmask.
- `iwl_mld_rx_mpdu()` processes a received MPDU.
- `iwl_mld_sync_rx_queues()` sends an internal sync request to all RX queues.
- `iwl_mld_handle_rx_queues_sync_notif()` handles per-queue sync responses.
- `iwl_mld_pass_packet_to_mac80211()` performs final validation and mac80211 delivery.
- `iwl_mld_handle_phy_air_sniffer_notif()` handles monitor PHY metadata notifications.

## Control Flow

The declarations split top-level receive entry from lower-level queue synchronization and monitor handling. Callers use `iwl_mld_sync_rx_queues()` when RX-side state changes must be observed by all RSS queues, and `iwl_mld_handle_rx_queues_sync_notif()` clears per-queue completion bits.

## Dependencies

It includes `mld.h` and requires NAPI, RX packet, RX command buffer, SKB, and mac80211 station types. The internal notification struct must remain DWORD-aligned because firmware echoes it without interpreting payload endianness.

## Integration Points

`rx.c` implements all declarations. `notif.c` dispatches firmware RX events into these functions. Aggregation code supplies DELBA payload definitions consumed by RX queue sync.

## Risks

The include guard comment incorrectly names `__iwl_mld_agg_h__`, which is cosmetic but confusing. The packed internal notification payload has no endian conversions by design; changing field use requires preserving that contract. Queue sync state is global to `mld->rxq_sync`, so callers should avoid overlapping sync operations.

## Test/Build Signals

Build catches payload type and prototype drift. Runtime validation comes from RX queue sync timeout and cookie mismatch logs in `rx.c`.
