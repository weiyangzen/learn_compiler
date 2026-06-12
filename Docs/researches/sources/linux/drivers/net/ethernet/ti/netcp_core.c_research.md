# Research: sources/linux/drivers/net/ethernet/ti/netcp_core.c

## Purpose
`netcp_core.c` implements the TI Keystone NetCP core platform driver. It creates NetCP netdevices from device tree, manages pluggable NetCP modules, registers ordered RX/TX hooks, owns Keystone Navigator DMA queues and pools, implements the main RX/TX data paths, and delegates switch/PHY/timestamp/address/VLAN behavior to modules.

## Important APIs/Data Structures
- Internal `struct netcp_device`, `struct netcp_inst_modpriv`, and `struct netcp_intf_modpriv` track platform instances, probed module instances, and per-interface module attachments.
- Global `netcp_devices` and `netcp_modules` lists are protected by `netcp_modules_lock`.
- Descriptor helper functions get/set KNAV descriptor fields with little-endian conversion and software data access.
- Exported APIs include `netcp_register_module`, `netcp_unregister_module`, `netcp_module_get_intf_data`, TX/RX hook register/unregister functions, and TX pipe init/open/close.
- Netdevice ops include open, stop, start_xmit, set_rx_mode, ioctl, get_stats64, VLAN add/delete, tx_timeout, mqprio setup, and hardware timestamp get/set.
- RX/TX data path uses KNAV queues, pools, DMA descriptors, NAPI, and `struct netcp_packet` hook state.

## Control Flow
Platform probe waits for KNAV DMA and QMSS readiness, enables runtime PM, creates each `netcp-interfaces` child as a netdevice, adds the instance to the global device list, then probes any already registered modules. Module registration adds the module to the global list and probes it against existing devices. Module probe finds a matching `netcp-devices` child, calls the module's probe callback, attaches the module to interfaces that reference it, and registers netdevices once a primary module is available.

Open allocates Navigator resources: RX/TX pools, TX completion queue, RX completion queue, RX free descriptor queues, queue notifiers, and an RX DMA channel. It then opens attached modules, enables RX/TX NAPI, enables queue notifications, refills RX pools, and wakes TX queues. Stop disables queues and carrier, removes address programming, disables notifications/NAPI, closes modules, drains RX and TX completion queues, checks descriptor loss, and frees Navigator resources.

TX pads short frames, maps skb linear and fragment data into a descriptor chain, runs ordered TX hooks so a module can select a TX pipe and add PS data, writes descriptor packet info/tag info/return queue/software skb pointer, maps the descriptor, and pushes it to the selected DMA queue. TX completion NAPI pops completed descriptors, retrieves the skb from software data, unmaps/frees descriptor chains, invokes optional TX timestamp callbacks, updates stats, wakes stopped subqueues, and frees skb.

RX NAPI pops RX completion descriptors, rebuilds an skb around the primary fragment, appends page fragments from chained descriptors, trims FCS for older hardware, fills `struct netcp_packet`, runs ordered RX hooks, updates stats, and submits the skb to the stack. RX pool refill replenishes FDQs according to configured depths.

## Dependencies
Depends on Linux platform, OF, runtime PM, netdevice, NAPI, VLAN, traffic-control mqprio, DMA mapping, and TI KNAV QMSS/DMA APIs. It depends on `netcp.h` for shared module/core contracts. Device tree properties include `netcp-interfaces`, `netcp-devices`, `rx-channel`, `rx-queue`, `rx-queue-depth`, `rx-pool`, `tx-pool`, `tx-completion-queue`, optional `efuse-mac`, and module phandles.

## Integration Points
NetCP modules plug into the core through `struct netcp_module` callbacks and ordered RX/TX hooks. Hardware integration is through KNAV descriptor pools, queues, DMA channels, completion notifiers, and optional eFuse MAC register mapping. Linux integration includes netdevice registration, multicast/unicast/promiscuous address sweeps, VLAN callbacks, hardware timestamp operations, and mqprio traffic-class setup.

## Risks
The code explicitly stores virtual pointers in 32-bit descriptor software fields and warns this will not work on 64-bit machines. DMA direction use is subtle and must match hardware expectations for RX buffers and TX descriptors. Descriptor chain cleanup is complex; partial mapping failures, queue drain, and stop paths must avoid leaks or double frees. A TX packet is dropped if no TX hook claims it, so module attach/order failures break transmission. `pkt_sz` handling in RX appears suspicious because it is masked from an initialized zero value rather than descriptor length, reducing the usefulness of the length mismatch warning. Runtime PM probe failure path does not call `pm_runtime_put_sync()` after a failed `pm_runtime_get_sync()`. Global module/device list interactions require careful locking during register/unregister/probe/remove.

## Test/Build Signals
Build requires TI KNAV DMA/QMSS APIs and NetCP modules using the exported symbols. Runtime validation should cover deferred probe until KNAV ready, module registration before and after platform probe, primary-module-triggered netdev registration, open/stop resource accounting, RX FDQ refill, TX with linear and fragmented skbs, TX completion and queue wake, RX hook failure drops, VLAN add/delete propagation, promiscuous/multicast address sweeps, hardware timestamp delegation, mqprio setup, tx timeout recovery, and descriptor leak/lost-count diagnostics.
