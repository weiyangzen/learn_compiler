# Research: sources/linux/drivers/net/ethernet/qlogic/qed/qed_vf.c

## Purpose

`qed_vf.c` implements the QED virtual-function side of the SR-IOV VF/PF control channel. It prepares mailbox TLVs, sends requests to the PF through the VF hardware trigger zone, waits for coherent-DMA replies, and exposes VF operations for acquire/release, queue start/stop, vport start/update/stop, tunneling, filters, coalescing, interrupt cleanup, bulletin polling, and link-state extraction.

The file is the VF slowpath bridge between upper QED/QEDE Ethernet logic and a PF-owned device. Most operations are serialized mailbox transactions whose layouts are defined in `qed_vf.h`.

## Important APIs and Data Structures

- Mailbox helpers: `qed_vf_pf_prep()`, `qed_send_msg2pf()`, `qed_vf_pf_req_end()`, and `qed_vf_pf_add_qid()` build TLV lists, trigger the PF, poll response status, and unlock the VF mailbox mutex.
- VF lifecycle APIs: `qed_vf_hw_prepare()`, `qed_vf_pf_release()`, `_qed_vf_pf_release()`, `qed_vf_pf_acquire()`, `qed_vf_pf_reset()`, and `qed_vf_hw_bar_size()`.
- Queue and vport APIs: `qed_vf_pf_rxq_start()`, `qed_vf_pf_txq_start()`, `qed_vf_pf_rxq_stop()`, `qed_vf_pf_txq_stop()`, `qed_vf_pf_vport_start()`, `qed_vf_pf_vport_update()`, and `qed_vf_pf_vport_stop()`.
- Configuration APIs: `qed_vf_pf_tunnel_param_update()`, `qed_vf_pf_filter_ucast()`, `qed_vf_pf_filter_mcast()`, `qed_vf_pf_set_coalesce()`, `qed_vf_pf_get_coalesce()`, and `qed_vf_pf_bulletin_update_mac()`.
- State/query APIs: `qed_vf_read_bulletin()`, `qed_vf_get_link_params()`, `qed_vf_get_link_state()`, `qed_vf_get_link_caps()`, resource getters, `qed_vf_check_mac()`, `qed_vf_get_fw_version()`, `qed_vf_get_igu_sb_id()`, and `qed_vf_set_sb_info()`.
- Primary data lives in `struct qed_vf_iov`, including DMA request/reply buffers, the bulletin board, acquire response copy, mailbox mutex, status block addresses, and doorbell-bar compatibility flags.

## Control Flow

Initialization begins in `qed_vf_hw_prepare()`: it reads VF opaque/concrete FIDs from BAR0, allocates `struct qed_vf_iov`, allocates coherent request/reply/bulletin buffers, sets initial doorbell mapping, attaches `vf_iov_info`, and sends an acquire request. The acquire path negotiates resources and capabilities, handles PF resource reduction requests, detects old PF fastpath-HSI behavior, updates chip and hwfn metadata, and may retry without mapped doorbells for legacy 100G PF compatibility.

Each mailbox command follows the same pattern: `qed_vf_pf_prep()` locks and clears buffers, a typed TLV is populated, optional extension TLVs are added, `CHANNEL_TLV_LIST_END` terminates the list, `qed_send_msg2pf()` writes the request DMA address and trigger to the VF zone, then the caller interprets `PFVF_STATUS_*` before `qed_vf_pf_req_end()` unlocks.

Queue start requests pass DMA ring addresses, status block indexes, and optional queue IDs. Modern PFs return producer/doorbell offsets; legacy PF paths derive them from acquired `hw_qid` or `cid` arrays. Vport update builds a compound TLV list only for requested changes such as activation, TX switching, multicast bins, accept flags, RSS, VLAN strip, accept-any-VLAN, and SGE/TPA.

Bulletin handling is asynchronous. `qed_iov_vf_task()` periodically reads the PF-written bulletin, verifies its CRC and version, updates shadow state, pushes forced MAC and UDP port changes to Ethernet callbacks, and invokes `qed_link_update()`.

## Dependencies

- Local QED headers: `qed.h`, `qed_sriov.h`, and `qed_vf.h`.
- Linux primitives: DMA coherent allocation, mutexes, CRC32, delays, memory barriers, Ethernet address helpers, and workqueues.
- Hardware access macros and registers: `REG_RD`, `REG_WR`, `PXP_VF_BAR0_*`, `ustorm_vf_zone`, `ustorm_trigger_vf_zone`, `MSTORM_QZONE_*`, `qed_db_addr_vf()`, and `__internal_ram_wr()`.
- PF/VF protocol definitions, TLV structs, status constants, bulletin content, and capability bits from `qed_vf.h`.
- Upper-layer callbacks from `qed_eth_cb_ops` for forced MAC and tunnel port propagation.

## Integration Points

- Called from QED VF probe/open/close paths to acquire PF resources and configure VF queues/vports.
- Consumed by QEDE through `qed_eth_ops` and common QED operations; queue handles and coalescing calls ultimately reach these VF mailbox operations.
- The PF side must understand the TLV protocol and write response status into the DMA reply buffer.
- The bulletin board is shared with PF firmware/driver code and feeds link state, forced MAC/VLAN policy, and UDP tunnel port state into the Ethernet driver.
- Capability negotiation controls later behavior, especially `PFVF_ACQUIRE_CAP_QUEUE_QIDS`, `PFVF_ACQUIRE_CAP_100G`, and legacy pre-fastpath-HSI handling.

## Risks

- Mailbox serialization depends on `qed_vf_pf_prep()` being immediately followed by a matching send/end path; missed `qed_vf_pf_req_end()` would leave the mutex locked.
- The send path polls bounded delays and returns `-EBUSY` on timeout; callers differ in whether they retry or fail immediately.
- Legacy PF compatibility branches derive producer and doorbell addresses differently, so incorrect capability detection can break fastpath queue operation.
- `qed_vf_check_mac()` forbids all MAC changes when a forced MAC bit is present; callers must treat PF policy as authoritative.
- Bulletin reads can return `-EAGAIN` when PF updates are in progress; the periodic task tolerates this but consumers only see the last valid shadow.
- Most functions assume `p_hwfn->vf_iov_info` is initialized; only a few helper getters check for NULL.

## Test and Build Signals

- Build coverage needs `CONFIG_QED_SRIOV` paths and VF builds, because many public declarations are conditional in `qed_vf.h`.
- Useful runtime signals are mailbox timeout notices, PF response status logs, acquire negotiation messages, and bulletin update logs.
- VF probe should allocate three coherent buffers, acquire resources, and expose nonzero queue/filter counts from the acquire response.
- Queue start smoke tests should validate returned producer and doorbell addresses for both modern and legacy PFs.
- There are no local unit tests; practical validation requires VF probe/open/traffic, ethtool coalescing, VLAN/MAC filter changes, link updates, and SR-IOV PF compatibility testing.
