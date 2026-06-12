# Research: sources/linux/drivers/scsi/fcoe/fcoe.c

## Purpose

`fcoe.c` is the software FCoE transport driver that binds a Linux `net_device` to libfc, the SCSI FC transport, and libfcoe's FIP controller. It creates and destroys FCoE instances, registers Ethernet packet handlers for FCoE and FIP ethertypes, manages FC local ports and NPIV vports, handles link/DCB notifications, and implements the main transmit and receive paths for Ethernet-encapsulated Fibre Channel frames.

## Important APIs/Data Structures

- Module parameters: `ddp_min`, `debug_logging`, `e_d_tov`, and `r_a_tov` tune DDP threshold, logging, and FC timeouts.
- Global state: `fcoe_config_mutex`, `fcoe_wq`, `fcoe_hostlist`, and per-CPU `fcoe_percpu` coordinate instance lifecycle and RX work.
- `struct fcoe_interface` from `fcoe.h` is the per-netdev anchor; this file fills its packet handlers, real device, offload exchange manager, removal flag, and traffic priorities.
- `fcoe_sysfs_templ`, `fcoe_libfc_fcn_templ`, `fcoe_nport_fc_functions`, `fcoe_vport_fc_functions`, and `fcoe_shost_template` are callback tables connecting this driver to fcoe sysfs, libfc, the FC transport class, and SCSI midlayer.
- Lifecycle APIs inside the file include `fcoe_interface_create()`, `fcoe_if_create()`, `_fcoe_create()`, `fcoe_destroy()`, `fcoe_destroy_work()`, `fcoe_if_destroy()`, and `fcoe_interface_cleanup()`.
- Data path APIs include `fcoe_rcv()`, `fcoe_receive_work()`, `fcoe_recv_frame()`, `fcoe_xmit()`, `fcoe_fip_recv()`, `fcoe_fip_vlan_recv()`, and `fcoe_fip_send()`.
- DDP/offload callbacks are routed through `fcoe_ddp_setup()`, `fcoe_ddp_target()`, `fcoe_ddp_done()`, `fcoe_netdev_features_change()`, and `fcoe_em_config()`.

## Control Flow

Module init allocates `fcoe_wq`, attaches `fcoe_sw_transport`, initializes per-CPU RX queues/work, registers netdevice/DCB notifiers, and attaches FC transport templates. Instance creation enters via the libfcoe transport callbacks or sysfs allocation path, then `_fcoe_create()` locks configuration and RTNL, creates the combined `fcoe_ctlr`/`fcoe_interface`, registers packet handlers and MAC filters, creates an `fc_lport`/`Scsi_Host`, configures netdev and libfc properties, allocates exchange managers, sets controller enabled state, and optionally starts link-up/FIP discovery.

Receive handling starts in the packet handler `fcoe_rcv()`. It validates link state, source/destination MAC expectations, frame length, and CPU selection, then queues the skb onto the selected per-CPU `fcoe_rx_list`. `fcoe_receive_work()` drains that list and calls `fcoe_recv_frame()`, which decapsulates the FCoE header/trailer, records SOF/EOF/CRC, filters invalid CRC or invalid FIP-mode LOGO frames, and passes valid FC frames to `fc_exch_recv()`.

Transmit handling starts from libfc through `fcoe_xmit()`. It handles FIP-encapsulated ELS special cases through `fcoe_ctlr_els_send()`, computes or delegates CRC, appends the FCoE trailer, pushes Ethernet/FCoE headers, sets VLAN acceleration where needed, fills source/destination MACs from the FIP controller and port state, configures LSO metadata when supported, updates statistics, and sends through `fcoe_port_send()`.

Destroy flow removes the interface from `fcoe_hostlist`, queues `fcoe_destroy_work()`, logs out of fabric, destroys libfc state, stops timers, cleans pending TX/RX queues, removes MAC filters and packet handlers, detaches SCSI/FC state, frees exchange managers and stats, drops references, and finally unregisters the sysfs controller device.

## Dependencies

This file depends on kernel netdevice, VLAN, DCB, workqueue, CPU, sysfs, and RTNL APIs; SCSI midlayer and FC transport APIs; libfc for FC local port, exchange, FCP, ELS, discovery, and vport operations; libfcoe for controller, transport, queue, CRC, LESB, WWN, and FIP helper functions; and FC/FCoE protocol definitions for headers, ethertypes, and constants.

## Integration Points

- Registers itself as the default `fcoe_transport` named `fcoe` through `fcoe_transport_attach()`.
- Provides sysfs controller callbacks for enabling/disabling, mode switching, LESB, selected FCF, and VLAN ID.
- Hooks `dev_add_pack()` for `ETH_P_FCOE` and `ETH_P_FIP`, including raw-real-device FIP VLAN discovery for VLAN devices.
- Integrates with lower-level Ethernet drivers via `netdev_ops` FCoE hooks such as enable/disable, WWN, HBAs, DDP, and advertised offload feature flags.
- Integrates with FC transport class for host attributes, BSG, vports, rport loss timeout, and LIP reset.
- Receives netdevice and DCB events to update link state, max frame size, offloads, and traffic priority.

## Risks

- Lifecycle correctness depends on a strict lock order around `fcoe_config_mutex`, RTNL, per-port timers, workqueues, sysfs device lifetime, and netdevice references.
- Packet handlers run in softirq context, so the design relies on deferring real FC receive processing to workqueues; direct calls could sleep in invalid context.
- `fcoe_hostlist_lookup()` computes `fcoe_to_ctlr(fcoe)` before checking `fcoe`; callers generally ensure existence, but the pattern is fragile.
- Error handling during `_fcoe_create()` has many partial-initialization steps; missing cleanup of packet handlers, module references, device references, or sysfs devices would leak state.
- MAC filtering and FIP mode transitions are sensitive: wrong `dest_addr`, `map_dest`, `data_src_addr`, or multicast membership can silently drop discovery or data frames.
- DDP/offload exchange manager sharing across VLANs on the same real device depends on hostlist serialization by `fcoe_config_mutex`.

## Test/Build Signals

- Build coverage should compile this with libfc/libfcoe and FC transport support, checking callback table signatures, packet handler prototypes, and `netdev_ops` hook compatibility.
- Runtime signals include successful `fcoe_transport_attach()`, creation through the transport/sysfs path, appearance of FC hosts and `ctlr_*` sysfs devices, link-up FIP solicitation, and SCSI scan after fabric login.
- Data path validation should exercise FCoE RX/TX with CRC offload both enabled and disabled, VLAN and non-VLAN netdevs, netdev feature changes, MTU changes, and DCB priority updates.
- Lifecycle testing should cover destroy during link events, netdev unregister, module unload with active instances, and NPIV vport create/disable/delete.
