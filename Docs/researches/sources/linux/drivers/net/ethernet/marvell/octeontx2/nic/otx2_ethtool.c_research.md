# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/nic/otx2_ethtool.c

## Purpose

`otx2_ethtool.c` implements PF and VF ethtool operations for the RVU NIC. It exposes driver identity, statistics, queue counts, ring parameters, interrupt coalescing, RSS hash configuration and contexts, ntuple flow hooks, pause frame control, timestamp capabilities, FEC settings/stats, and link mode settings.

## Important APIs and Data Structures

The main exported APIs are `otx2_set_ethtool_ops` and `otx2vf_set_ethtool_ops`, which assign PF or VF `struct ethtool_ops`.

Statistics are described by `struct otx2_stat` arrays for hardware device stats, driver stats, and per-queue stats. PF stats additionally include CGX MAC stats, reset count, and FEC corrected/uncorrected counters; VF stats omit CGX/FEC link details.

RSS operations use `struct otx2_rss_info` from `pfvf->hw.rss_info`, including key, indirection table, flow-key configuration, RSS size, and enable flag. RX classification operations delegate to MCAM flow APIs in `otx2_flows.c`.

Link, FEC, and firmware auxiliary data flow through CGX mailbox messages, especially `cgx_get_aux_link_info`, `cgx_get_phy_fec_stats`, `cgx_set_fec_param`, and `cgx_set_link_mode`.

## Control Flow

PF ethtool ops are collected in `otx2_ethtool_ops`; VF ops reuse many PF helpers but use VF-specific driver strings and reduced stats.

Stats collection builds string names in the same order that `otx2_get_ethtool_stats` writes values. It first refreshes device and queue stats, conditionally fetches CGX/RPM stats, records reset count, and selects FEC counters from MAC or PHY firmware data.

Queue and ring changes stop and reopen the netdev if it is running. `otx2_set_channels` validates nonzero queue counts, blocks changes when receive queues are used by tc police action, updates real queue counts, and adjusts XDP queues. `otx2_set_ringparam` validates RX buffer length and CQE size, normalizes queue sizes to hardware-supported powers, then restarts if needed.

Coalescing updates shared CQ timer/frame thresholds, enforces matching adaptive Rx/Tx settings, clamps values to hardware limits, and reprograms all CINTs when running.

RSS hash field changes manipulate hardware flow-key bits, with restrictions such as mandatory IP src/dst and ESP/AH plus VLAN limits. RSS table/key/context operations call `otx2_set_rss_key`, `otx2_set_rss_table`, and `otx2_rss_ctx_flow_del`.

RX NFC operations check that the interface is running and ntuple is enabled, then delegate insert/delete/get/list to flow APIs.

## Dependencies

The file depends on Linux ethtool, PCI, net timestamping, link mode, and Ethernet helpers. It includes `otx2_common.h`, `otx2_ptp.h`, and `cgx_fw_if.h`. Its implementation relies heavily on mailbox helpers, queue/stat update functions, RSS functions, flow functions, timestamp functions, and CGX link/FEC firmware structures declared elsewhere.

## Integration Points

`otx2_pf.c` calls `otx2_set_ethtool_ops` after registering the netdev and `otx2vf_set_ethtool_ops` is exported for VF setup. `otx2_flows.c` provides ntuple operations. `otx2_ptp.c` supplies the PHC index. `otx2_common.h` provides queue, stats, RSS, and feature state. Link and FEC settings integrate with AF/CGX firmware through mailbox messages.

## Risks

String and value ordering for stats must remain synchronized. Queue/ring changes during a running interface depend on stop/open rollback behavior; an error after stopping may leave changed software state. RSS field combinations must respect hardware key width, especially ESP/AH and VLAN. `otx2_get_rxfh` skips AF_XDP zero-copy queues without filling replacement values, so callers depend on preinitialized indirection arrays.

Many operations silently return `-EOPNOTSUPP`, `-EIO`, or firmware errors depending on device type and runtime state. Changes must preserve PF/VF differences and internal LBK/SDP link behavior.

## Test and Build Signals

Useful signals include `ethtool -S`, `-l/-L`, `-g/-G`, `-c/-C`, `-n/-N`, `-x/-X`, `--show-fec/--set-fec`, timestamp info, and link setting commands against PF and VF devices. Build coverage should include kernels with RX NFC, RSS contexts, PTP, FEC, and CN10K RPM capability. Runtime validation should cover interface-up restarts, RSS disabled paths, ntuple disabled paths, and firmware mailbox failures.
