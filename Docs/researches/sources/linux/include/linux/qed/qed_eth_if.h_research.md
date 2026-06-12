# Research: sources/linux/include/linux/qed/qed_eth_if.h

## Purpose
`qed_eth_if.h` is the public Ethernet client interface for QED. It defines vport, queue, filter, RSS, tunneling, PTP, DCB, statistics, and callback structures, plus the `qed_eth_ops` function table exported to the Ethernet upper driver.

## Important APIs/Data Structures
- Queue start data: `struct qed_queue_start_common_params`, `struct qed_rxq_start_ret_params`, and `struct qed_txq_start_ret_params`.
- Device/vport state: `struct qed_dev_eth_info`, `struct qed_start_vport_params`, `struct qed_update_vport_params`, and `struct qed_update_vport_rss_params`.
- Filtering: `struct qed_ntuple_filter_params`, `struct qed_filter_ucast_params`, `struct qed_filter_mcast_params`, RX mode and xcast enums.
- Callback/feature ops: `struct qed_eth_cb_ops`, optional `struct qed_eth_dcbnl_ops`, `struct qed_eth_ptp_ops`, and `struct qed_eth_ops`.
- Entry points: `qed_get_eth_ops()` and `qed_put_eth_ops()`.

## Control Flow
A client obtains `qed_eth_ops`, uses common ops to probe/start slowpath, registers Ethernet callbacks, fills device info, starts a vport, starts RX/TX queues with descriptor chains and status block indexes, configures filters/RSS/tunnels/PTP as needed, handles CQE completions, gathers stats, then stops queues/vports and releases ops.

## Dependencies
It includes `<linux/list.h>`, `<linux/if_link.h>`, `eth_common.h`, `qed_if.h`, and `qed_iov_if.h`. Optional sections depend on `CONFIG_DCB` and `CONFIG_QED_SRIOV`.

## Integration Points
- Bridges public client code to Ethernet HSI descriptors in `eth_common.h`.
- Uses common QED device lifecycle, interrupt, chain, link, and stats types from `qed_if.h`.
- SR-IOV hooks come through `qed_iov_if.h`; DCB hooks are shaped to match kernel DCB netlink operations.
- PTP functions integrate with hardware timestamp configuration and clock adjustment.

## Risks
- Queue handles and doorbell pointers returned from start calls must be paired with the right stop calls.
- RSS tables use fixed sizes matching firmware constants; partial or oversized tables can misprogram receive steering.
- Filter add/delete/replace semantics differ by filter type and can affect VF/vport isolation.
- Optional ops pointers may be absent depending on kernel config; clients must guard feature use.

## Test/Build Signals
- Build matrix should include DCB/SR-IOV/PTP enabled and disabled configurations.
- Runtime tests should cover vport start/update/stop, RX/TX queue lifecycle, unicast/multicast/promisc filters, tunnel port updates, ntuple/aRFS, coalescing, stats, and PTP timestamp paths.
