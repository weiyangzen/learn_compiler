# Research: sources/linux/drivers/net/hyperv/netvsc_drv.c

## Purpose

`netvsc_drv.c` is the Linux netdevice-facing Hyper-V synthetic network driver. It binds the VMBus NIC device to a `struct net_device`, exposes normal Ethernet operations, coordinates RNDIS/NVSP setup through helper functions, handles transmit and receive conversion between SKBs and Hyper-V packets, and manages SR-IOV VF failover so a VF can be attached as a slave data path.

## Important APIs/Data Structures

- `device_ops` wires the driver into the networking stack with `ndo_open`, `ndo_stop`, `ndo_start_xmit`, MTU/MAC changes, stats, queue selection, BPF, and XDP transmit callbacks.
- `ethtool_ops` exposes driver info, channels, RSS hash key/indirection table, ring parameters, link settings, stats strings, register dump data, and feature toggles.
- `struct net_device_context` is the private netdev state used throughout the file for the Hyper-V device pointer, `nvdev` RCU pointer, VF pointer, delayed link/VF work, stats, RSS tables, XDP state, and VF association metadata.
- `struct netvsc_device_info` snapshots attach-time tunables: number of channels, send/receive section sizes and counts, RSS key, and optional BPF program.
- `struct hv_netvsc_packet`, RNDIS packet headers, page buffers, and per-packet-info records are built in `netvsc_xmit()` for outbound traffic.

## Control Flow

- Module initialization validates `ring_size`, derives `netvsc_ring_bytes`, registers the netdevice notifier, then registers `netvsc_drv` as a VMBus driver. Exit reverses those registrations.
- VMBus probe allocates an Ethernet netdev, initializes `net_device_context`, allocates per-CPU VF stats, calls `rndis_filter_device_add()` under RTNL, configures features and MTU limits, registers the netdevice, adds it to `netvsc_dev_list`, and attempts to pair any already-present VF.
- Open calls `rndis_filter_open()`, reflects RNDIS link state into carrier/queue state, and opens the paired VF if present. Close disables TX, closes RNDIS, drains VMBus rings with `netvsc_wait_until_empty()`, and closes the VF.
- Transmit first checks whether a live VF should carry the packet. Otherwise it prepares an RNDIS packet in SKB headroom, adds hash/VLAN/LSO/checksum PPIs as needed, builds Hyper-V page buffers, timestamps the SKB, and calls `netvsc_send()`.
- Receive is entered through `netvsc_recv_callback()` after RNDIS parsing has assembled `nvchan->rsc`. XDP runs first; accepted frames become SKBs via `netvsc_alloc_recv_skb()`, receive metadata is applied, stats are updated, and packets are delivered through GRO or reflected through `netvsc_xdp_xmit()`.
- Channel, MTU, and ring changes detach the active RNDIS/netvsc device, build a new one from `netvsc_device_info`, and attempt rollback on attach failure.
- Link notifications enqueue `struct netvsc_reconfig` records, and delayed work rate-limits carrier transitions, queue enable/disable, and peer notifications.
- VF events arrive through the netdevice notifier. The file matches VFs by PCI slot serial and MAC address, links them as upper/lower devices, installs an RX handler that retargets VF RX SKBs to the synthetic netdev, and switches the host datapath through `netvsc_switch_datapath()`.

## Dependencies

- Kernel networking primitives: netdev operations, ethtool, SKBs, NAPI/GRO, VLAN helpers, checksum helpers, XDP/BPF hooks, netdevice notifiers, RTNL, RCU, per-CPU stats, and net namespaces.
- Hyper-V/VMBus and RNDIS/NVSP interfaces declared through `hyperv_net.h`, including `rndis_filter_*`, `netvsc_send()`, `netvsc_device_add/remove()`, channel callbacks, and datapath switching.
- VF support depends on PCI device metadata, upper/lower netdevice links, RX handlers, and namespace moves.

## Integration Points

- The VMBus driver entry points are `netvsc_probe()`, `netvsc_remove()`, `netvsc_suspend()`, and `netvsc_resume()`.
- Linux userspace sees a standard Ethernet netdevice with ethtool controls for channels, RSS, ring parameters, stats, link settings, and feature changes.
- `rndis_filter.c` supplies device creation/removal, RNDIS open/close, MAC programming, RSS programming, and offload negotiation used here.
- The lower Hyper-V channel layer sends and receives the actual NVSP packets; this file supplies packet formatting, NAPI delivery, queue selection, and high-level state management.
- SR-IOV integration uses netdevice notifier events to couple the synthetic NIC and VF into one logical interface.

## Risks

- Detach/attach paths must preserve configuration and recover correctly. Failures during MTU, channel, or ring changes can leave the netdev detached if rollback also fails.
- VF datapath switching relies on event ordering and completion signaling from host VF association. Namespace moves, notifier replay, and hibernation paths can reorder events.
- Transmit builds protocol metadata in SKB headroom and SKB control buffer; headroom, linearization, page-buffer count, and offload metadata bugs can corrupt outbound packets.
- RCU and RTNL assumptions are central. Accessing `nvdev` or `vf_netdev` outside the expected protection can race remove, unregister, or suspend.
- XDP and LRO interact: `netvsc_fix_features()` disables LRO when XDP is installed, so feature changes must keep offload state synchronized with the host and VF.

## Test/Build Signals

- Build signal: `CONFIG_HYPERV_NET` compilation must resolve `device_ops`, `ethtool_ops`, `netvsc_drv`, and all RNDIS/netvsc helper references.
- Probe signal: a Hyper-V NIC should register a netdev, set the MAC from RNDIS device info, expose ethtool stats, and create the requested channel count when NVSP version supports it.
- Traffic signal: TX should exercise RNDIS PPI construction for VLAN, checksum, LSO, and hash cases; RX should validate GRO delivery, RSC coalescing output, XDP pass/drop/redirect/TX, and per-channel stats.
- VF signal: registering, opening, closing, moving namespaces, and unregistering a matching VF should attach/detach cleanly and switch the datapath without losing the synthetic fallback.
- Suspend/resume signal: saved `netvsc_device_info` should restore channels, rings, RSS key, and XDP program after reattach.
