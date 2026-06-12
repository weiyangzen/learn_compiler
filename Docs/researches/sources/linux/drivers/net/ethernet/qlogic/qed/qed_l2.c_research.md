# Research: sources/linux/drivers/net/ethernet/qlogic/qed/qed_l2.c

## Purpose
`qed_l2.c` implements QED Ethernet/L2 slowpath support and exports the `qed_eth_ops` table used by the protocol driver. It manages L2 queue CIDs, vport start/update/stop ramrods, RX/TX queue start/stop/update, unicast/multicast/accept-mode filtering, vport statistics, aRFS/GFT filtering, queue coalescing accessors, tunneling configuration, and PF/VF dispatch.

## Important APIs/Data Structures
- `struct qed_l2_info` stores the number of queue zones and per-zone usage bitmaps protected by a mutex.
- `struct qed_queue_cid` instances are allocated by `qed_eth_queue_to_cid()` and carry relative/absolute vport, queue, stats, CID, SB, VF, and ownership information for RX/TX queue ramrods.
- Public setup APIs are `qed_l2_alloc()`, `qed_l2_setup()`, and `qed_l2_free()`.
- Vport APIs include `qed_sp_eth_vport_start()`, the private PF/VF wrapper `qed_sp_vport_start()`, `qed_sp_vport_update()`, and `qed_sp_vport_stop()`.
- Queue APIs include `qed_eth_rxq_start_ramrod()`, `qed_eth_txq_start_ramrod()`, `qed_eth_rx_queue_stop()`, `qed_eth_tx_queue_stop()`, and `qed_sp_eth_rx_queues_update()`.
- Filter paths use `struct qed_filter_ucast`, `struct qed_filter_mcast`, `struct qed_filter_accept_flags`, `qed_sp_eth_filter_ucast()`, `qed_mcast_bin_from_mac()`, and private protocol wrappers.
- Statistics helpers gather M-, U-, T-, P-storm and port statistics into `struct qed_eth_stats`, with reset-baseline support through `cdev->reset_stats`.
- The exported `qed_eth_ops_pass` table wires this file into the external QED Ethernet interface and is returned by `qed_get_eth_ops()`.

## Control Flow
- L2 allocation skips non-L2 personalities, allocates `p_l2_info`, determines queue-zone count from PF resources or VF-acquired queue counts, and creates one usage bitmap per queue zone. Setup initializes the bitmap mutex, while free releases partially initialized arrays safely.
- Queue start first allocates/acquires a CID, converts relative vport/queue/stat IDs to firmware-absolute IDs for PFs, reserves a per-queue-zone usage index, and then posts the RX or TX start ramrod. Successful RX start returns an internal producer pointer; successful TX start returns a doorbell pointer. Stop posts the matching stop ramrod or VF-PF request and releases the queue CID on success.
- Vport start posts a PF vport start ramrod or sends a VF-PF vport start request. The PF ramrod sets MTU, VLAN removal, TTL drop, untagged behavior, PTP handling, default drop-all RX mode, TPA/GRO settings, TX switching, control-frame checks, and software FID.
- Vport update builds one firmware ramrod from `qed_sp_vport_update_params`, including active flags, VLAN/default VLAN, TX switching, anti-spoofing, RSS, multicast bins, accept modes, control-frame checks, and TPA/SGE updates. VF updates are redirected through VF-PF mailbox helpers.
- Public protocol wrappers such as `qed_start_vport()`, `qed_update_vport()`, `qed_start_rxq()`, `qed_start_txq()`, and stop helpers select the correct hwfn in CMT by RSS index, normalize per-hwfn queue IDs, and call the slowpath helpers.
- RSS update copies protocol RSS inputs, splits the indirection table per hwfn for CMT, and disables RSS update if all entries on a hwfn point to the same queue.
- Filter configuration translates protocol RX mode, unicast, and multicast requests into QED filter structures. Unicast supports add/remove/move/replace/flush at the firmware command level, while the protocol wrapper exposes add/delete/replace. Multicast hashes MACs into approximate multicast bins.
- Statistics collection iterates hwfns, acquires PTT for PFs when needed, reads per-queue storm stats and lead-hwfn port stats, and subtracts a reset baseline if present. Reset zeroes vport-specific storm stats and refreshes the baseline while preserving link-change count semantics.
- aRFS mode config programs GFT search profile selection, while ntuple filter config posts add/delete GFT filter ramrods and optionally maps VF filters to VF vports/RSS.
- Tunneling configuration posts PF tunnel updates for VXLAN/Geneve ports on each hwfn and updates SR-IOV bulletin UDP ports for VFs.

## Dependencies
- Depends on QED core device/hwfn state, context CID allocation, firmware resource mapping (`qed_fw_vport`, `qed_fw_l2_queue`, `qed_fw_rss_eng`), slowpath queue APIs, register/PTT access, DMAE, MCP public port stats, DCB/PTP/SRIOV/VF mailbox helpers, tunnel configuration, and firmware HSI ramrod/stat structures.
- Uses Linux kernel CRC32C/bit-reversal helpers for multicast bin hashing, mutexes, vmalloc/kzalloc allocation, PCI/module headers, and Ethernet address helpers.
- External interface types come from `<linux/qed/qed_eth_if.h>` and common QED operation tables.

## Integration Points
- `qed_get_eth_ops()` is the main exported symbol. Consumers use its operation table to register callbacks, start/stop vports and queues, configure filters/tunnels/aRFS, read stats, and handle fastpath CQEs.
- PF paths post firmware ramrods directly through SPQ; VF paths proxy operations through `qed_vf_pf_*` mailbox functions.
- Queue handles returned to the Ethernet protocol driver are opaque `struct qed_queue_cid *` values later used for stop and coalescing queries.
- SR-IOV integration appears in queue-CID VF parameters, filter proxying, VF resource accounting, bulletin updates, and tunnel port propagation.
- CMT integration splits queues/RSS across hwfns using `rss_id % cdev->num_hwfns` and per-hwfn queue indices.

## Risks
- `qed_l2_alloc()` can return early on allocation failure after partially allocating `p_l2_info` and bitmaps; later cleanup must be called by the broader allocation error path to avoid leaks.
- Queue CID release only happens after successful stop; failed stop paths leave handles owned by the caller and require careful retry/cleanup policy.
- Queue IDs are modified in place by `qed_start_rxq()` and `qed_start_txq()` when divided by `num_hwfns`, so callers must not reuse the same parameter object expecting the original global queue ID.
- RSS update silently disables firmware RSS changes for degenerate CMT tables by clearing `params->update_rss_flg`, which can surprise callers expecting exact requested state.
- Multicast add is implemented as an explicit set of approximate bins, not an incremental add; callers must provide the complete desired list.
- PF/VF behavior differs substantially for stats, queue producers, filters, coalescing, and vport operations; regressions often appear only in one personality.
- Coalescing reads depend on DMAE access to CAU memory and valid queue GTT entries; invalid timeset fields return `-EINVAL`.
- `qed_filter_ucast_common()` supports firmware operations not exposed by every wrapper, so future callers must set add/remove vport IDs correctly for move/replace/flush.

## Test/Build Signals
- Build with PF, VF, SR-IOV, DCB, PTP, and CMT configurations to cover conditional operation-table fields and PF/VF branches.
- Exercise vport start/update/stop with GRO/TPA enabled and disabled, inner VLAN removal, default VLAN, TX switching, accept-any-VLAN, anti-spoofing, and control-frame checks.
- Start/stop RX and TX queues across multiple hwfns and VFs, including legacy VF queue-CID flags, and verify CID/usage bitmap release after stop.
- Test RSS update on single-hwfn and CMT devices, including all-indirection-entries-equal cases and mixed owner queues.
- Validate unicast MAC, VLAN, MAC/VLAN add/delete/replace paths; multicast empty, maximum-count, and over-maximum paths; and promisc/multicast-promisc RX mode.
- Compare stats before/after reset for PF and VF, including port stats only on the lead hwfn and reset baseline subtraction.
- Exercise aRFS enable/disable modes, ntuple add/delete/drop filters, VF ntuple mapping, queue coalescing reads, tunnel UDP port updates, and VF bulletin MAC update requests.
