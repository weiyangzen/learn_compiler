# Research: sources/linux/drivers/net/ethernet/intel/idpf/idpf_ethtool.c

## Purpose
`idpf_ethtool.c` implements the IDPF netdevice ethtool surface. It exposes RSS configuration, channel and ring sizing, interrupt coalescing, link settings, flow steering, statistics strings/values, timestamping capabilities, and hardware timestamp statistics through `struct ethtool_ops`.

## Important APIs/Data Structures
The exported integration point is `idpf_set_ethtool_ops()`, which assigns `idpf_ethtool_ops` to a `struct net_device`. The ops table wires ethtool callbacks such as `.get_rxfh`, `.set_rxfh`, `.get_channels`, `.set_channels`, `.get_ringparam`, `.set_ringparam`, `.get_ethtool_stats`, `.get_coalesce`, `.set_coalesce`, `.get_rxnfc`, `.set_rxnfc`, `.get_ts_info`, and `.get_ts_stats`.

Flow steering uses `struct idpf_fsteer_fltr`, `struct ethtool_rx_flow_spec`, and virtchnl2 flow rule payloads (`struct virtchnl2_flow_rule_add_del`, `struct virtchnl2_flow_rule_info`, `struct virtchnl2_proto_hdrs`, and `struct virtchnl2_rule_action_set`). RSS uses cached `struct idpf_rss_data` from `vport_config->user_config`. Statistics are described by local `struct idpf_stats` arrays for port, Tx queue, and Rx queue counters, with offsets into `struct idpf_vport`, `struct idpf_tx_queue`, and `struct idpf_rx_queue`.

## Control Flow
Most callbacks take the vport control lock with `idpf_vport_ctrl_lock()` and then translate the netdev to `struct idpf_vport`. Flow steering insertion validates unsupported flow extensions, sideband capability, maximum rule count, and target queue; builds a virtchnl rule for TCP/UDP IPv4; sends `VIRTCHNL2_OP_ADD_FLOW_RULE`; then stores a sorted copy of the ethtool flow spec under `flow_steer_list_lock`. Deletion sends `VIRTCHNL2_OP_DEL_FLOW_RULE` and removes the matching cached entry.

RSS getters return the cached key/LUT and hide the indirection table as zeroes when RXHASH is disabled. RSS setters update the cached key/LUT and call `idpf_config_rss()` immediately if the vport is up. Channel and ring setters update user configuration and trigger `idpf_initiate_soft_reset()` for queue-count, descriptor-count, or TCP data split changes.

Statistics are reported with a fixed string and data length based on maximum queues, not currently active queues. `idpf_get_ethtool_stats()` collects per-queue counters into port-level reporting counters, emits port stats, then emits real queue stats or zero-filled placeholders under RCU. Coalesce callbacks find the queue vector for a queue index, read or update dynamic/static ITR state, and write ITR registers when static coalescing is selected.

Timestamp queries use the PTP state from `adapter->ptp`; `get_ts_info` reports the PHC index and supported hwtstamp filters when available, and `get_ts_stats` aggregates vport timestamp counters plus per-Tx-queue skipped timestamp counters.

## Dependencies
This file depends on IDPF core structures from `idpf.h`, PTP helpers from `idpf_ptp.h`, and mailbox/virtchnl operations from `idpf_virtchnl.h`. It also depends on kernel ethtool, netdev, RCU, spinlock, u64 stats, RSS, and PTP clock APIs. Hardware programming is indirect through helpers such as `idpf_config_rss()`, `idpf_add_del_fsteer_filters()`, `idpf_initiate_soft_reset()`, and `idpf_vport_intr_write_itr()`.

## Integration Points
`idpf_lib.c` calls `idpf_set_ethtool_ops()` during netdev configuration. Soft resets requested here feed back into the vport lifecycle in `idpf_initiate_soft_reset()`. Flow-steering list cleanup is handled by lifecycle code in `idpf_lib.c`. PTP capability reporting integrates with timestamp mode setup in the netdev hwtstamp operations. Queue vector lookups (`idpf_find_rxq_vec()` and `idpf_find_txq_vec()`) are shared helpers for per-queue coalescing.

## Risks
The stats ABI relies on constant queue maxima; changing max queue accounting or string order can break userspace ethtool callers. Flow steering currently accepts only TCP/UDP IPv4 paths in the local switch; unsupported flow specs must remain rejected before mailbox submission. The source contains duplicated tokens visible in this subset (`idpf_get_channels` has a repeated parameter line, and `idpf_get_ethtool_stats` has a duplicated `u16 num_rxq;`), which are build risks if present in the compiled tree. Several callbacks assume valid vport configuration arrays and PTP pointers after locking, so lifecycle ordering around reset/remove is important.

## Test/Build Signals
Useful build signals are successful compilation of the ethtool ops table and absence of warnings around duplicated declarations. Runtime signals include `ethtool -k`, `ethtool -x/-X`, `ethtool -l/-L`, `ethtool -g/-G`, `ethtool -c/-C`, `ethtool -S`, `ethtool -n/-N`, and `ethtool -T` producing stable output before and after queue-count or ring-size soft resets. Timestamp stats should change when hardware Tx/Rx timestamping is enabled and traffic is timestamped.
