# Research: sources/linux/include/scsi/libfcoe.h

## Purpose
`libfcoe.h` defines the common Fibre Channel over Ethernet support layer used by FCoE low-level drivers. It exposes FIP controller state, Fibre Channel Forwarder discovery state, per-port receive queues, transport registration hooks, and helpers that connect Ethernet devices to `libfc` local ports.

## Important APIs/Data Structures
- `enum fip_state` and `enum fip_mode` model controller enablement, FIP versus non-FIP selection, and VN2VN probing/claiming.
- `struct fcoe_ctlr` is the central FIP/FCoE controller object. It owns the selected FCF, discovered FCF list, timers, work items, FLOGI tracking, address state, and low-level driver callbacks for sending FIP frames and changing MAC addresses.
- `struct fcoe_fcf` represents a discovered Fibre Channel Forwarder, keyed by switch/fabric names, FC-MAP, VFID, and MAC address.
- `struct fcoe_rport` stores VN2VN remote-port metadata over a `libfc` remote-port private object.
- `struct fcoe_transport`, `struct fcoe_port`, `struct fcoe_percpu_s`, and `struct fcoe_netdev_mapping` provide the software-HBA and netdevice binding surface.
- Exported helpers include `fcoe_ctlr_init()`, `fcoe_ctlr_link_up()`, `fcoe_ctlr_recv()`, `fcoe_libfc_config()`, `fcoe_fc_crc()`, transport attach/detach, and sysfs create/destroy store handlers.

## Control Flow
Drivers allocate a controller and port, initialize the FIP mode with `fcoe_ctlr_init()`, report link transitions with `fcoe_ctlr_link_up()` and `fcoe_ctlr_link_down()`, and feed incoming FIP frames to `fcoe_ctlr_recv()`. The controller uses timers and work items for FCF selection, keep-alive, receive processing, and reset activity. Data-path receive work is queued per CPU through `fcoe_percpu_s`, while pending frames for a local port are throttled through `fcoe_check_wait_queue()` and `fcoe_queue_timer()`.

## Dependencies
This header depends on Linux networking (`net_device`, `sk_buff`, Ethernet address sizes), workqueues/timers/local locks, `libfc`, `fc_fcoe.h`, and FCoE sysfs classes. The callbacks assume the embedding driver also manages `fc_lport` lifetime and netdevice access.

## Integration Points
The file bridges three subsystems: Ethernet devices, `libfc` Fibre Channel local/remote ports, and the SCSI FC transport/sysfs model. `fcoe_libfc_config()` configures the `fc_lport` function template, `fcoe_transport_attach()` publishes vendor transports, and `fcoe_ctlr_*` sysfs helpers expose controller and FCF selection state.

## Risks
The controller state is concurrency-heavy: timer work, receive work, skb queues, mutexes, and spinlocks all touch overlapping state. FIP mode is documented as immutable after initialization, so changing it late risks inconsistent link behavior. Address selection, FLOGI retry state, and FCF discovery keys must stay coherent or fabric login and failover can select the wrong forwarder.

## Test/Build Signals
Build coverage comes from FCoE drivers and `libfcoe` users compiling against the exported structures and callbacks. Runtime signals include successful controller attach/detach, FIP discovery, FLOGI handling, sysfs create/destroy, receive queue draining, and link-speed/LESB reporting.
