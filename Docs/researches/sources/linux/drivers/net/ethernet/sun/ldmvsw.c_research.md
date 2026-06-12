# Research: sources/linux/drivers/net/ethernet/sun/ldmvsw.c

## Purpose
`ldmvsw.c` implements the Sun4v LDOM virtual switch port driver. It binds VIO devices of type `vsw-port`, creates one Linux Ethernet netdevice per switch port, and delegates most packet, protocol, and channel behavior to shared `sunvnet_common.c` helpers. Its local responsibilities are module registration, VIO probing/removal, virtual-network grouping, netdevice allocation, basic ethtool/netdev operation wiring, and port-specific setup for LDOM virtual switch semantics.

## Important APIs/Data Structures
- Module metadata: `DRV_MODULE_NAME`, `DRV_MODULE_VERSION`, `DRV_MODULE_RELDATE`, `version`, and `MODULE_*` declarations identify the driver as `ldmvsw` version `1.2`.
- Version negotiation: `vsw_versions[]` advertises VIO protocol versions 1.8, 1.7, 1.6, and 1.0 in descending preference order.
- Static port MAC: `vsw_port_hwaddr` is the fixed local hardware address used for netdevices representing switch ports.
- Netdevice operations: `vsw_ops` wires open, stop, RX mode, MAC address, address validation, TX timeout, transmit, queue selection, and optional poll-controller callbacks.
- Ethtool operations: `vsw_ethtool_ops` exposes driver info, message-level get/set, and link reporting.
- Global vnet tracking: `vnet_list` and `vnet_list_mutex` maintain a list of shared `struct vnet` objects keyed by parent virtual-network-switch local MAC address.
- VIO/LDC operation tables: `vsw_ldc_cfg` selects `sunvnet_event_common`, MTU 64, and unreliable LDC mode; `vsw_vio_ops` delegates attribute exchange and handshake completion to common helpers.
- VIO driver registration: `vsw_port_match`, `vsw_port_driver`, `vsw_init()`, and `vsw_exit()` bind and unbind the `vsw-port` VIO driver.

## Control Flow
Module load enters `vsw_init()`, logs the version string, and registers `vsw_port_driver` with the VIO subsystem. Module unload calls `vio_unregister_driver()` and then `vsw_cleanup()` to free the remaining shared `struct vnet` list.

Probe starts in `vsw_port_probe()`. It grabs the machine description, reads the port's `remote-mac-address` and `id` properties, then calls `vsw_get_vnet()` to find the parent `virtual-network-switch` node and obtain its `local-mac-address` plus `cfg-handle`. `vsw_get_vnet()` reuses an existing `struct vnet` with the same local MAC or allocates and initializes a new one under `vnet_list_mutex`.

After machine-description data is gathered, probe allocates a netdevice with `vsw_alloc_netdev()`. That helper uses `alloc_etherdev_mqs()` with `VNET_MAX_TXQS`, sets headroom/tailroom for the virtual-network packet format, assigns the fixed switch-port MAC, names the device as `vif<handle>.<port_id>`, installs netdev and ethtool ops, sets TX timeout and checksum/scatter-gather features, constrains MTU to `ETH_MIN_MTU` through `VNET_MAX_MTU`, and attaches the VIO device as parent.

Probe then initializes `struct vnet_port`: it copies the remote MAC from the 64-bit property into bytes, points the port at the shared `struct vnet` and netdevice, marks it as a switch port, disables TSO because it misbehaves in bridge use, sets `vsw = 1` so common macros use the port netdevice, negotiates VIO protocol state with `vio_driver_init()`, allocates the LDC channel with `vio_ldc_alloc()`, installs driver data, adds NAPI, links the port into the vnet port list with RCU, sets the clean timer, registers the netdevice, adds the port TX queue, enables NAPI, brings the VIO port up, forces carrier off until an `LDC_EVENT_UP`, and logs the resulting port.

Open flow is handled by `ldmvsw_open()`, which resets the VIO channel, resets the common vnet port state, and brings the VIO port up. TX flow enters `vsw_start_xmit()`, which delegates to `sunvnet_start_xmit_common()` using `vsw_tx_port_find()` to return the current port. Queue selection uses `vsw_select_queue()` and returns the port's `q_index`. RX mode, close, MAC address, TX timeout, NAPI polling, and optional netpoll behavior are mostly delegated to common helpers.

Removal in `vsw_port_remove()` reverses probe state: delete VIO and clean timers, disable NAPI, unregister the netdevice, unlink the RCU port list entry, wait for RCU readers, remove the TX queue from the shared vnet, delete NAPI, free TX buffers, free the LDC channel, clear driver data, and free the netdevice. Probe failure paths perform the matching subset of cleanup after registration or allocation failures.

## Dependencies
- Linux networking core headers provide netdevice, Ethernet address, ethtool, VLAN, checksum/scatter-gather feature, NAPI, skb, and TX timeout support.
- Kernel infrastructure headers provide module, init/exit, mutex, slab allocation, delays, highmem, types, and logging.
- Optional IPv6 support includes ICMPv6 headers when `CONFIG_IPV6` is enabled.
- IP/ICMP/route networking headers are included for common virtual-network behavior used through shared helpers.
- SPARC sun4v VIO/LDC interfaces are provided by `<asm/vio.h>` and `<asm/ldc.h>`.
- The driver directly includes `"sunvnet_common.h"` and relies on its `struct vnet`, `struct vnet_port`, constants, macros, and common helper functions.
- Machine-description helpers are required for properties and graph traversal, including `mdesc_grab()`, `mdesc_release()`, `mdesc_get_property()`, `mdesc_for_each_arc()`, and `mdesc_arc_target()`.

## Integration Points
- VIO subsystem integration is through the `vsw-port` device ID table, `vio_register_driver()`, `vio_driver_init()`, `vio_ldc_alloc()`, `vio_port_up()`, and `vio_unregister_driver()`.
- Netdevice integration is through `alloc_etherdev_mqs()`, `register_netdev()`, `unregister_netdev()`, `netdev_ops`, `ethtool_ops`, NAPI registration, carrier state, feature flags, MTU bounds, and queue selection.
- Shared sunvnet integration is central: common helpers implement close, transmit, receive-mode programming, MAC address setting, TX timeout, poll-controller behavior, event handling, VIO attribute negotiation, handshake completion, NAPI polling, clean timer expiry, TX queue add/remove, and TX buffer freeing.
- Machine-description integration links each port to a parent `virtual-network-switch` by walking back arcs and reading `local-mac-address`, `cfg-handle`, `remote-mac-address`, and `id`.
- Concurrency integration uses `vnet_list_mutex` for global vnet lookup/allocation, `vp->lock` for port-list and TX queue updates, RCU list deletion plus `synchronize_rcu()` for port removal, and timers/NAPI for asynchronous channel cleanup and packet processing.

## Risks
- Probe depends on machine-description property presence and expected property widths. Missing `remote-mac-address`, `id`, parent `local-mac-address`, or `cfg-handle` prevents binding.
- `vsw_get_vnet()` keys shared vnets only by `local_mac`; if the platform description can expose duplicate local MACs for distinct switches, ports would be grouped together.
- The static local MAC address is intentionally synthetic for switch-port netdevices, so behavior depends on the virtual switch and common code using the remote MAC and VIO protocol correctly.
- Failure cleanup is split across several labels. Any future resource added to probe must be placed carefully in both normal remove and the correct failure path.
- RCU/list/timer/NAPI teardown ordering is important because common code can still observe ports during event, poll, timer, or transmit paths.
- TSO is explicitly disabled due to bridge behavior; enabling it without resolving that constraint would risk packet corruption or incorrect bridge forwarding.

## Test/Build Signals
- Build coverage depends on the driver being compiled in a SPARC sun4v environment with VIO/LDC and `sunvnet_common` definitions available.
- `CONFIG_NET_POLL_CONTROLLER` conditionally adds `.ndo_poll_controller`; `CONFIG_IPV6` conditionally includes ICMPv6 support.
- Runtime bind signals include `ldmvsw` version logging, successful `vio_register_driver()`, successful `register_netdev()`, and per-port logs showing `LDOM vsw-port` and the remote MAC.
- Runtime failure signals are explicit `pr_err()` messages for missing machine-description properties, inability to get a vnet, netdevice allocation failure, and netdevice registration failure.
- Functional validation should observe VIO negotiation through the common handshake callbacks, `LDC_EVENT_UP` carrier transition, TX queue assignment by `q_index`, NAPI polling through `sunvnet_poll_common`, and clean teardown without the `Ports not removed by VIO subsystem!` cleanup warning.
