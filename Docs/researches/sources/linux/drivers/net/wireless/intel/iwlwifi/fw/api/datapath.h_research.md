# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/fw/api/datapath.h

## Purpose

This header defines data-path group command IDs and payloads for queueing, MU-MIMO groups, timing measurements, channel estimation, monitor notifications, thermal dual-chain requests, RLC/SAD chain configuration, RX BAID management, scheduler queue configuration, and security key programming.

## Important APIs/data structures

- `enum iwl_data_path_subcmd_ids` names data-path commands and notifications.
- MU-MIMO group structures carry membership and user-position bitmaps.
- Time-sync structures configure TM/FTM measurement and report GP2/ARTB timestamps and measurement notifications.
- `struct iwl_channel_estimation_cfg` filters channel-estimation matrix collection.
- `struct iwl_rlc_config_cmd` combines RLC RX-chain settings and SAD antenna policy.
- RX BAID structures describe add/modify/remove actions and allocation responses.
- `struct iwl_scd_queue_cfg_cmd` configures scheduler queue add/remove/modify operations.
- `struct iwl_sec_key_cmd` adds, modifies, or removes firmware security keys.

## Control flow

Callers choose a data-path subcommand, populate the corresponding structure, and send it via the grouped command path. Union-based commands such as RX BAID, SCD queue config, and security key config use an action/operation field to decide which union member is valid. Firmware notifications from the same group drive monitor, PM, thermal, MU group, and RX queue synchronization behavior.

## Dependencies

The header relies on firmware context action conventions, station/TID masks, endian types, Ethernet address length, and command group IDs. Other API headers provide referenced structures for RX queues, HE/TLC, beacon filtering, and related data-path features.

## Integration points

This is a major interface between mac80211 state and firmware data-plane resources: aggregation reorder sessions, TX scheduler queues, encryption keys, RX chain policy, timing measurement tooling, and diagnostics all pass through this ABI.

## Risks

Union payloads require strict operation/action matching. Queue and BAID commands must keep station masks, TIDs, sequence numbers, and window sizes aligned with mac80211 state. Security key commands carry raw key material and replay counters, so wrong flags or offsets can break encryption or replay protection.

## Test/build signals

Build signals include MVM data-path code compiling against all command structures. Runtime signals include successful queue allocation/removal, RX BA session setup/teardown, accepted key commands for supported ciphers, monitor notifications, and no firmware errors under aggregation and rekey workloads.
