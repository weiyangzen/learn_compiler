# Research: sources/linux/drivers/net/ethernet/sun/sunvnet.c

## Purpose
This file implements the Sun Logical Domains virtual network front-end driver. It owns netdevice creation per virtual network, vnet-port discovery/removal, queue selection, ethtool stats presentation, and glue to common VIO/LDC datapath code in `sunvnet_common.c`.

## Important APIs/Data Structures
The central structures are `struct vnet` and `struct vnet_port` from `sunvnet_common.h`. This file defines `vnet_ops` for netdevice methods, `vnet_ethtool_ops` for driver info/message level/link/statistics, `vnet_versions` for VIO protocol negotiation, `vnet_ldc_cfg` for LDC channel setup, and `vnet_vio_ops` for VIO attribute/handshake callbacks.

Important functions include `vnet_new`, `vnet_find_or_create`, `vnet_cleanup`, `vnet_find_parent`, `vnet_port_probe`, `vnet_port_remove`, `vnet_tx_port_find`, `vnet_select_queue`, and wrappers around common open/close/xmit/rx-mode/poll-controller functions.

## Control Flow
Module initialization registers a VIO driver for `vnet-port` devices. During port probe, the driver grabs the machine description, finds the parent network node by following back arcs and reading `local-mac-address`, creates or reuses a `struct vnet` keyed by that MAC, reads the port `remote-mac-address`, allocates and initializes a `struct vnet_port`, sets up VIO driver state and LDC, adds NAPI, inserts the port into the vnet list/hash under lock, assigns a TX queue, starts the clean timer, enables NAPI, and brings the VIO port up.

The netdevice is created only once per local MAC with up to `VNET_MAX_TXQS` TX queues. TX queue selection looks up the destination MAC in the port hash and falls back to an available switch port. Removal disables timers/NAPI, removes the port from RCU lists, waits for readers, shuts down the clean timer, releases TX queue accounting and buffers, frees LDC resources, and frees the port. Module exit unregisters the VIO driver and removes vnet netdevices after all ports are gone.

## Dependencies
The file depends on Linux netdevice, ethtool, etherdevice, mutex, highmem, VLAN, optional IPv6 headers, route/ICMP headers, SPARC VIO and LDC APIs, machine-description APIs, and the common sunvnet definitions/functions.

## Integration Points
This is the device-discovery and netdevice-facing half of the Sun LDOM virtual network driver. `sunvnet_common.c` supplies the exported datapath, VIO attribute, event, NAPI, ring, multicast, and queue-accounting helpers. The VIO core calls the configured send_attr/handle_attr/handshake callbacks and LDC event callback.

## Risks
Port lists and hashes are RCU-read in the TX path and modified under the vnet spinlock, so removal must preserve the `synchronize_rcu` ordering. Queue selection depends on remote MAC hashes and switch-port fallback; missing or down ports cause drops. The file assumes VIO unregister has removed ports before `vnet_cleanup`, enforced by `BUG_ON`. Per-port ethtool stats sizing depends on `vp->nports` matching the RCU list.

## Test/Build Signals
Build requires the SPARC VIO/LDC environment and `sunvnet_common` symbols. Runtime tests should cover vnet creation from machine-description MACs, multiple ports per vnet, switch-port preference, TX queue assignment/removal, ethtool stat names and values, NAPI enable/disable on probe/remove, and module exit with all ports removed.
