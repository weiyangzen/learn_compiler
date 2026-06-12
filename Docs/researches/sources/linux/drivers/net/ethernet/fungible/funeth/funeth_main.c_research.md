# Research: sources/linux/drivers/net/ethernet/fungible/funeth/funeth_main.c

## Purpose
`funeth_main.c` is the core Fungible Ethernet PCI/netdev driver. It owns PCI probe/remove, devlink setup, port discovery, netdev creation/destruction, link event handling, data-path bring-up/tear-down, interrupt management, queue resizing, RSS setup, XDP mode transitions, SR-IOV VF configuration, and netdevice operations.

## Important APIs/Data Structures
- PCI entry points are `funeth_probe()`, `funeth_remove()`, and `funeth_sriov_configure()`, registered in `funeth_driver`.
- Netdev operations are gathered in `fun_netdev_ops`, including open/stop, transmit, stats, MTU/MAC updates, XDP, VF controls, and timestamp config.
- Queue lifecycle helpers include `fun_alloc_rings()`, `fun_free_rings()`, `fun_advance_ring_state()`, `fun_up()`, `fun_down()`, `fun_replace_queues()`, and `fun_change_num_queues()`.
- Port/admin helpers include `fun_port_write_cmds()`, `fun_port_read_cmds()`, `fun_port_create()`, `fun_port_destroy()`, `fun_create_and_bind_tx()`, and `fun_config_rss()`.
- IRQ state is managed with `struct fun_irq` objects stored in `fp->irqs` XArray.
- RSS state uses `fp->rss_cfg`, `fp->rss_dma_addr`, `fp->rss_key`, `fp->indir_table`, `fp->indir_table_nentries`, and `fp->rss_hw_id`.
- XDP state uses `fp->xdp_prog`, `fp->xdpqs`, and `fp->num_xdpqs`.

## Control Flow
Probe allocates devlink, enables the Fungible device with admin queue parameters, discovers port count, creates netdevs, restarts service work, and registers devlink. Netdev creation allocates an etherdev, creates/binds a Fungible port, reads port attributes, initializes RSS and optional stats DMA, sets netdev feature flags and ethtool ops, registers a devlink port, optionally initializes kTLS, and finally registers the netdev. Opening the netdev allocates SW and device queue resources, creates a VI, publishes queue pointers through RCU, enables IRQ/NAPI, binds RSS or a single CQ, enables the port, and starts TX queues. Closing disables the port path, carrier, TX queues, RSS/VI/IRQs, and frees queues.

Queue depth changes use disruptive replacement through `fun_replace_queues()`: allocate new SW rings, bring the old path down, then attempt to bring the new path up. Queue count changes use `fun_change_num_queues()`: allocate added queues, enable their IRQs, copy retained queues into a new array, shrink RSS before dropping Rx queues, publish new queue arrays with RCU, adjust real queue counts, disable excess IRQs, and prune unused IRQ objects. XDP setup creates per-CPU XDP TX queues when enabling XDP on a running device and modifies Rx queue headroom through admin CQ commands.

Async admin events enter `fun_event_cb()`. Port notifications update link state under `link_seq`; resource count events schedule service work to destroy or recreate ports. Remove unregisters devlink, disables SR-IOV, stops service work, destroys ports, disables the device, and frees devlink.

## Dependencies
- Kernel PCI, netdevice, XDP/BPF, VLAN, rtnetlink, devlink, hwtstamp, and SR-IOV APIs.
- Fungible core device/admin helpers from `funeth.h`, `fun_queue.h`, `fun_port.h`, and devlink/kTLS/TxRx headers.
- Queue creation/free implementations in `funeth_tx.c` and `funeth_rx.c`.
- EtHTool callback installation from `funeth_ethtool.c`.

## Integration Points
- Transmit is delegated to `fun_start_xmit()` and XDP xmit to `fun_xdp_xmit_frames()`.
- Rx/Tx NAPI poll functions are installed when queue IRQ objects are allocated.
- EtHTool channel, ring, coalescing, RSS, FEC, and port operations call back into helpers here.
- Devlink port registration uses `SET_NETDEV_DEVLINK_PORT()` and `devlink_port_register()`.
- SR-IOV callbacks write ADI attributes for VF MAC, VLAN, and rate settings.
- Admin event callbacks link the lower Fungible admin queue to netdev carrier and port lifecycle.

## Risks
- Queue pointer replacement relies on RTNL and RCU ordering; premature free or missing `synchronize_net()` would be data-path unsafe.
- Queue-count shrink must update RSS before removing Rx queues, or hardware can deliver packets to destroyed CQs.
- `fun_replace_queues()` intentionally does not restore old queues after new data-path bring-up failure; users may be left with the interface down.
- XDP MTU constraints depend on page size, headroom, Ethernet/VLAN header, and tailroom calculations.
- Optional kTLS init failure is ignored; feature exposure must only happen if init succeeds.
- Stats DMA allocation and free sizes must match all allocated MAC/FEC counters.
- SR-IOV disable refuses assigned VFs, so error handling must preserve vport state until disable is safe.

## Test/Build Signals
- PCI probe/remove and module unload should show clean devlink, netdev, IRQ, queue, RSS, and port cleanup.
- `ip link set up/down`, MTU and MAC changes, carrier events, and admin event simulation exercise the main control paths.
- EtHTool channel/ring/RSS changes while up and down should verify both incremental and replacement queue flows.
- XDP attach/detach should test headroom admin updates, per-CPU XDP queues, MTU rejection, and redirect target feature flags.
- SR-IOV enable/disable and VF MAC/VLAN/rate commands should verify ADI writes and vport bookkeeping.
