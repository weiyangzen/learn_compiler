# Research: sources/linux/drivers/net/ethernet/intel/iavf/iavf_ethtool.c

## Purpose

`iavf_ethtool.c` implements the iavf driver's `struct ethtool_ops` surface. It exposes link settings, driver identity, statistics, ring sizing, interrupt coalescing, Flow Director ntuple rules, advanced RSS hash-field configuration, channel count changes, and RSS key/LUT access to userspace through ethtool.

This file is mostly an adapter layer: it converts ethtool request structures into internal iavf adapter state and virtchnl-ready filter/RSS structures. Actual PF communication is deferred through `adapter->aq_required` flags and helper paths implemented elsewhere.

## Important APIs/Data Structures

- `struct iavf_stats` describes one statistic by display string, field size, and offset from a base structure.
- `iavf_gstrings_stats` exposes VF-level counters from `struct iavf_adapter.current_stats`.
- `iavf_gstrings_queue_stats` exposes per-ring packet and byte counters from `struct iavf_ring.stats`.
- `iavf_ethtool_ops` registers all ethtool callbacks used by the driver.
- `iavf_get_link_ksettings()` reports VF link speed and duplex using either advanced Mbps reporting or legacy virtchnl speed enums.
- `iavf_get_ethtool_stats()`, `iavf_get_stat_strings()`, and helpers fill ethtool statistics buffers.
- `iavf_get_ringparam()` and `iavf_set_ringparam()` expose and update Rx/Tx descriptor counts.
- `iavf_get_coalesce()`, `iavf_set_coalesce()`, and per-queue variants map ethtool coalesce values to ring ITR settings.
- Flow Director conversion helpers map between ethtool flow constants and `enum iavf_fdir_flow_type`.
- `iavf_add_fdir_ethtool()`, `iavf_del_fdir_ethtool()`, `iavf_get_ethtool_fdir_entry()`, and `iavf_get_fdir_fltr_ids()` implement ethtool RX classification rule management.
- Advanced RSS callbacks use `struct ethtool_rxfh_fields`, internal `struct iavf_adv_rss`, and virtchnl hash/header bitmasks.
- RSS callbacks use `struct ethtool_rxfh_param` to exchange RSS key, indirection table, hash function, and symmetric XOR transform.

## Control Flow

Statistics callbacks build the expected string/data shape from static stat definition arrays. Queue stats are read under RCU and `u64_stats_fetch_begin/retry` to avoid torn 64-bit values.

Ring sizing accepts only normal Rx/Tx pending counts, validates against `IAVF_MIN_*D` and `IAVF_MAX_*D`, aligns to `IAVF_REQ_DESCRIPTOR_MULTIPLE`, stores the new descriptor counts, and triggers `iavf_reset_step()` when the netdev is running.

Coalesce callbacks read or modify ring `itr_setting` values. When adaptive coalescing is enabled, direct usec changes are rejected for that direction. On success the ring and q-vector target ITR values are updated; programming is left to the interrupt path.

FDIR rule insertion starts in `iavf_set_rxnfc()` for `ETHTOOL_SRXCLSRLINS`. `iavf_add_fdir_ethtool()` checks feature enablement and duplicate locations, allocates `struct iavf_fdir_fltr`, fills it from the ethtool flow spec, validates masks, checks duplicate match keys, parses user-defined flex words, fills the virtchnl add message, then calls `iavf_fdir_add_fltr()`. Deletion routes to `iavf_fdir_del_fltr()`. Query callbacks reconstruct ethtool flow specs from stored filter objects.

Advanced RSS field setting parses an ethtool flow type into packet header bits, parses requested RXH fields into hash field bits, builds a virtchnl advanced RSS config, then either updates an existing active config or appends a new request to `adapter->adv_rss_list_head`. The watchdog later sends the AQ request.

RSS key/LUT setting validates the hash function, toggles symmetric/asymmetric Toeplitz mode when supported, copies user key and LUT data into the adapter, and invokes `iavf_config_rss()`.

## Dependencies

- Linux ethtool, netdev, RCU, u64 stats, flow classification, and RSS APIs.
- Internal driver definitions from `iavf.h`, including `struct iavf_adapter`, ring structures, capability macros, AQ flags, locks, and helper declarations.
- Flow Director helpers and types from `iavf_fdir.h`/`iavf_fdir.c`.
- Advanced RSS helpers such as `iavf_fill_adv_rss_cfg_msg()` and `iavf_find_adv_rss_cfg_by_hdrs()`, declared outside this file.
- Virtchnl enums and bit definitions for FDIR actions and RSS algorithms.

## Integration Points

- `iavf_set_ethtool_ops()` is called from `iavf_init_config_adapter()` in `iavf_main.c` after PF resource negotiation and netdev setup.
- FDIR ethtool rules share `adapter->fdir_list_head` and `adapter->fdir_fltr_lock` with tc u32 FDIR rules in `iavf_main.c` and message construction in `iavf_fdir.c`.
- RSS changes feed into `iavf_config_rss()` and AQ request flags consumed by `iavf_process_aq_command()` in `iavf_main.c`.
- Channel count changes set `adapter->num_req_queues`, request ITR reinit, and call the reset path to renegotiate queues and interrupts with the PF.
- Feature enablement is controlled by netdev feature bits and PF capability macros; ethtool callbacks generally return `-EOPNOTSUPP` when the PF did not negotiate support.

## Risks

- Several operations depend on asynchronous PF responses. Ettool calls may succeed after local enqueue but before the PF has accepted the change.
- FDIR mask support is intentionally limited to full or empty masks; unsupported partial masks fail.
- User-defined flex word offsets are tightly constrained and interpreted relative to packet layout; incorrect offsets can return `-EINVAL` or `-EOPNOTSUPP`.
- Ring size and channel changes reset the device when running, so ordering with in-flight traffic and pending AQ operations is important.
- Advanced RSS updates can return `-EBUSY` if a matching config is not active yet; callers must tolerate asynchronous state.
- `iavf_get_rxnfc()` reports `adapter->fdir_active_fltr`, while raw tc u32 FDIR filters are intentionally skipped in ethtool location listing.

## Test/Build Signals

- Compile coverage must include kernel ethtool API signatures for `get_rxfh`, `set_rxfh`, `get_rxfh_fields`, coalesce, ringparam, and channel callbacks.
- Runtime smoke signals include `ethtool -S`, `ethtool -g/-G`, `ethtool -c/-C`, `ethtool -l/-L`, `ethtool -x/-X`, and ntuple rule add/delete/query.
- FDIR tests should cover IPv4/IPv6 TCP/UDP/SCTP/AH/ESP/user flows, duplicate location and duplicate match handling, drop vs queue actions, invalid queue indexes, and disabled `NETIF_F_NTUPLE`.
- RSS tests should cover symmetric XOR support only when advanced RSS capability is negotiated, invalid hash fields, and queue indexes in the indirection table.
- No standalone tests are defined in this file; behavior is validated through kernel build, driver load, ethtool commands, and PF virtchnl responses.
