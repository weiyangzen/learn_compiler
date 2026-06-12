# Research: sources/linux/drivers/net/ethernet/rocker/rocker_main.c

## Purpose
`rocker_main.c` is the PCI/netdev core for the Rocker virtual switch driver. It owns hardware discovery, MSI-X setup, DMA rings, command/event transport, per-port `net_device` registration, NAPI TX/RX processing, ethtool support, switchdev/FIB/netevent notifier integration, and dispatch into a "world" implementation such as OF-DPA.

## Important APIs/Data Structures
- `rocker_cmd_exec()` is the central synchronous/asynchronous command submission API used by this file and `rocker_ofdpa.c`; callers provide TLV prepare/process callbacks over a command DMA descriptor.
- `struct rocker_wait` wraps completion wait state for command descriptors and hardware self-tests.
- `struct rocker_dma_ring_info` and `struct rocker_desc_info` are manipulated by helper routines for head/tail movement, gen-bit readiness, descriptor errors, cookies, buffer mapping, and credits.
- `rocker_port_netdev_ops` implements open, stop, xmit, MAC address, MTU, physical port name, neighbor destroy, and parent ID hooks.
- `rocker_port_ethtool_ops` exposes driver info, link, link settings, and eight hardware statistics fetched with command TLVs.
- `rocker_world_ops[]` currently contains `rocker_ofdpa_ops` and abstracts port mode policy, switchdev objects, FIB events, neighbor events, and learned MAC events.

## Control Flow
Module init registers netdevice and netevent notifiers, then registers `rocker_pci_driver`. `rocker_probe()` enables PCI resources, maps BAR0, initializes MSI-X, performs register/IRQ/DMA self-tests, resets the device, initializes command/event DMA rings, requests command/event IRQs, creates an ordered workqueue, probes all ports, registers FIB and switchdev notifiers, and records the switch ID.

Per-port probing allocates an Ethernet netdev, reads the port mode, initializes the Rocker world if needed, reads or randomizes the MAC address, attaches netdev/ethtool/NAPI hooks, initializes carrier state, allocates per-port world private data, registers the netdev, and runs world port initialization. Opening a port allocates TX/RX rings and RX SKBs, requests TX/RX IRQs, opens the world port, enables NAPI, enables the physical port unless `proto_down`, and starts the queue. Stopping reverses that order.

TX starts in `rocker_port_xmit()`, builds nested TLVs for skb fragments, DMA maps fragments, commits the descriptor, and stops the queue if the ring fills. TX NAPI reclaims completed descriptors, unmaps fragments, updates stats, frees SKBs, wakes the queue, and returns credits. RX NAPI consumes completed descriptors, parses RX TLVs, unmaps the old buffer, pushes skb data, sets `offload_fwd_mark` when requested, submits skb to the stack, allocates a replacement skb, returns descriptors to hardware, and posts credits.

Command IRQ handling wakes the descriptor's wait object or clears completion state for nowait commands. Event IRQ handling parses link-change and MAC/VLAN-seen events, updates carrier or forwards learned MAC/VLAN notifications into world ops. Switchdev, netdevice upper-link, FIB, and ARP neighbor events are translated to world callbacks, often through the ordered workqueue under RTNL.

## Dependencies
This file depends on PCI, MSI-X, DMA mapping, NAPI, netdevice, ethtool, switchdev, rtnetlink, FIB notifier, ARP/neighbour events, workqueues, and the Rocker hardware/TLV headers. It directly includes `rocker_hw.h`, `rocker.h`, and `rocker_tlv.h`, and depends on `rocker_ofdpa_ops` provided by `rocker_ofdpa.c`.

## Integration Points
The command/event format is TLV-based and shared with `rocker_tlv.c/.h`. `rocker_cmd_exec()` is the main integration point for OF-DPA flow/group programming. The net stack enters through `net_device_ops`, ethtool, switchdev notifiers, netdevice upper-link notifier, netevent neighbor notifier, and FIB notifier. Hardware integration occurs through BAR registers, MSI-X vectors, DMA descriptor rings, and Rocker-specific command/event TLVs.

## Risks
Descriptor ownership is sensitive to head/tail/gen-bit ordering and credit posting; errors can cause ring stalls or use-after-free of descriptor cookies. `rocker_wait_event_timeout()` ignores its `timeout` parameter and always waits `HZ / 10`, so callers cannot tune command waits. `rocker_dma_rings_fini()` frees the event ring buffers with `DMA_BIDIRECTIONAL` although they were allocated as `DMA_FROM_DEVICE`, which is a mapping-direction mismatch risk. Switchdev/FIB work is asynchronous, so reference holding and RTNL coverage are critical. `rocker_world_port_pre_init()` returns `0` even after a world pre-init error, which can mask failures after freeing `wpriv`.

## Test/Build Signals
Build coverage requires the Rocker driver and its headers, including `rocker_ofdpa.c` and TLV helpers. Runtime signals include probe logs, hardware self-test failures, MSI-X vector count validation, command timeout errors, descriptor error logs, NAPI TX/RX stats, ethtool link/stat commands, switchdev bridge/VLAN/FDB operations, ARP neighbor updates, and IPv4 route offload behavior.
