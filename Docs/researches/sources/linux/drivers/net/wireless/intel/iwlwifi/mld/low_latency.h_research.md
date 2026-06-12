# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/low_latency.h

## Purpose
This header defines the data model and public APIs for MLD low-latency detection and activation.

## Important APIs/data structures
- `struct iwl_mld_low_latency_packets_counters` stores a spinlock and per-MAC VO/VI packet counters, cacheline aligned for datapath use.
- `enum iwl_mld_low_latency_cause` separates traffic, debugfs, and VIF-type causes.
- `struct iwl_mld_low_latency` stores worker state, timestamps, per-MAC windows/results, counter array, and a stopped flag.
- Public functions initialize/free/restart cleanup, update a VIF cause, update packet counters, stop detection, and restart detection.

## Control flow
The header does not implement detection, but its fields encode the flow: data path updates counters, delayed work calculates results, and cause bits on VIFs determine whether firmware low latency should be enabled.

## Dependencies
It depends on spinlocks, wiphy delayed work, `NUM_MAC_INDEX_DRIVER`, and MLD/mac80211 types provided by includers.

## Integration points
`mld.h` embeds `struct iwl_mld_low_latency`. `low_latency.c` implements the APIs. `iface.h` stores VIF cause bits and provides `iwl_mld_vif_low_latency()`. `mac80211.c` and datapath code call update/restart hooks.

## Risks
Counter memory is dynamically sized by number of RX queues and must be allocated before packet updates. Cause bits are independent, so clearing one cause must not disable firmware low-latency while another cause remains set.

## Test/build signals
Builds should validate cacheline alignment and type visibility. Runtime tests should verify allocation failure handling, per-cause aggregation, stopped flag behavior, and cleanup across firmware restart.
