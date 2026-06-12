# Research: sources/linux/drivers/net/ethernet/cavium/liquidio/lio_vf_rep.c

## Purpose
`lio_vf_rep.c` implements switchdev VF representor net_devices for LiquidIO PF operation. It creates one representor per enabled VF when the device is in switchdev eswitch mode, forwards representor packets to firmware, receives VF-representor packets from the Octeon output queue dispatch path, syncs representor state/name/MTU to firmware, and polls VF representor statistics.

## Important APIs/Data Structures
- `lio_vf_rep_ndev_ops` provides representor `ndo_open`, `ndo_stop`, `ndo_start_xmit`, timeout, physical port name, stats, MTU change, and parent ID operations.
- `lio_vf_rep_send_soft_command()` allocates a soft command, sends `OPCODE_NIC_VF_REP_CMD`, waits for completion, interprets `struct lio_vf_rep_resp`, and copies optional response payloads.
- `lio_vf_rep_create()` and `lio_vf_rep_destroy()` manage representor netdev allocation, registration, delayed stats polling, and cleanup.
- `lio_vf_rep_pkt_xmit()` sends a linear SKB through the parent PF TX queue using `OPCODE_NIC_VF_REP_PKT`.
- `lio_vf_rep_pkt_recv()` is the dispatch callback for received representor packets; it maps firmware `ifidx` to a representor netdev, rebuilds the SKB data/frags, and injects it into the host stack with `netif_rx()`.
- The netdevice notifier syncs `NETDEV_REGISTER` and `NETDEV_CHANGENAME` to firmware as `LIO_VF_REP_REQ_DEVNAME`.

## Control Flow
Creation is gated by `oct->eswitch_mode == DEVLINK_ESWITCH_MODE_SWITCHDEV` and `oct->sriov_info.sriov_enabled`. For each allocated VF, the driver allocates an Ethernet netdev, assigns min/max MTU and representor ops, stores `struct lio_vf_rep_desc` private state, computes `ifidx = pf_num * 64 + vf_index + 1`, registers the netdev, starts delayed stat polling, and stores the netdev in `oct->vf_rep_list`. After all devices are created, it registers `lio_vf_rep_pkt_recv()` for `OPCODE_NIC_VF_REP_PKT`.

Open/stop both send a state request to firmware and only update host carrier/queue state after success. MTU changes send `LIO_VF_REP_REQ_MTU` before writing `ndev->mtu`. Stats polling sends `LIO_VF_REP_REQ_STATS`, swaps the returned 64-bit counters, updates `vf_rep->stats`, and reschedules itself every 200 ms.

TX validates representor state, rejects fragmented SKBs, maps the packet for DMA, prepares a soft command with ordered PKI tag type, and frees/unmaps the SKB in `lio_vf_rep_packet_sent_callback()`. RX takes the first DROQ buffer, copies the linear head, attaches the remaining page fragment when needed, removes firmware headers, sets Ethernet protocol, and delivers to the network stack.

## Dependencies
- Linux netdevice, notifier, PCI, VLAN, SKB, DMA, completion, and delayed work APIs.
- `lio_vf_rep.h` for descriptor state and timing constants.
- Shared firmware ABI from `liquidio_common.h`, especially representor request/response and stats structures.
- Soft-command, IQ, DROQ, dispatch, and parent `struct lio` helpers from the LiquidIO stack.

## Integration Points
- Depends on PF switchdev/SR-IOV state stored in `struct octeon_device`.
- Registers an Octeon dispatch handler so `octeon_droq.c` can route representor packets by `OPCODE_NIC_VF_REP_PKT`.
- Uses the parent PF netdev and `GET_LIO(parent_ndev)` to select the TX queue.
- Netdev naming and physical port naming expose representors to Linux switchdev userspace as `pf<pf>vf<vf>`.

## Risks
- Representor RX rejects multi-buffer packets; firmware must keep representor packets in a single buffer.
- TX drops all fragmented SKBs instead of linearizing, so callers rely on stack features/MTU to avoid frags.
- Stats work is self-rescheduling; all destroy/error paths must cancel it before freeing the netdev.
- `lio_vf_rep_get_ndev()` depends on the fixed PF stride of 64 and `CN23XX_MAX_VFS_PER_PF + 1`; changing VF numbering requires matching firmware changes.
- Soft-command timeout/status handling maps many failures to `-EIO`, so diagnostics depend on firmware and PCI logs.

## Test/Build Signals
- Build with LiquidIO PF switchdev and SR-IOV support enabled.
- Runtime signals include successful representor netdev registration, dispatch registration, open/stop firmware acknowledgments, and recurring stats updates.
- Exercise representor rename, MTU changes, carrier state, TX/RX packet forwarding, stats direction swap, and cleanup after partial creation failure.
