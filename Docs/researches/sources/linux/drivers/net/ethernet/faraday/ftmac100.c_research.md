# Research: sources/linux/drivers/net/ethernet/faraday/ftmac100.c

## Purpose
This file implements the Faraday FTMAC100 10/100 platform Ethernet driver. It owns platform probe/remove, netdev registration, descriptor-ring allocation, interrupt-to-NAPI receive/transmit servicing, MII/ethtool access, multicast filtering, MTU handling, and DMA mapping for packet buffers.

## Important APIs/Data Structures
- `struct ftmac100_descs` groups the coherent RX and TX descriptor rings.
- `struct ftmac100` is the private netdev state: MMIO base, IRQ, coherent descriptor DMA address, ring indices, TX lock, NAPI instance, and `mii_if_info`.
- `ftmac100_netdev_ops` wires open, stop, xmit, MAC address validation, MII ioctl, MTU change, and RX mode updates into the network stack.
- `ftmac100_ethtool_ops` exposes driver info, link state, link settings, and autoneg restart through the generic MII helpers.
- `ftmac100_of_ids` and `ftmac100_driver` bind the platform driver to `"andestech,atmac100"`.

## Control Flow
Probe obtains MMIO and IRQ resources, allocates an Ethernet device, initializes NAPI and MII callbacks, maps registers, registers the netdev, and generates a random address if firmware did not provide a valid one. Open allocates coherent descriptor rings and RX pages, requests the IRQ, resets the hardware, programs RX/TX ring base addresses, MAC address, RX filter bits, and enables NAPI, queues, and interrupts. The hard IRQ disables all device interrupts and schedules NAPI. `ftmac100_poll()` reads ISR bits, drains RX descriptors up to budget, completes TX descriptors, handles error/link-change status, then re-enables interrupts on completion. TX maps the skb head, fills one TX descriptor, marks it DMA-owned behind a write barrier, and pokes TX polling. Stop disables interrupts/queue/NAPI, stops MAC DMA, frees the IRQ, and releases all mapped buffers and coherent rings. Remove unregisters the netdev and tears down mappings and NAPI.

## Dependencies
The driver depends on Linux platform-device, netdevice, NAPI, DMA mapping, MII, ethtool, interrupt, I/O accessor, and Ethernet helper APIs. It includes `ftmac100.h` for register offsets, control bits, and descriptor layout. It relies on firmware or platform data for resources and optionally for `platform_get_ethdev_address()`.

## Integration Points
The network stack enters through `net_device_ops` and ethtool through `ethtool_ops`. Generic MII ioctls and ethtool helpers call the driver's MDIO read/write routines. The device tree match table integrates with platform bus probing. Runtime packet flow integrates with NAPI and `netif_receive_skb()`, while DMA ownership is coordinated through descriptor bits defined in the local header.

## Risks
- RX and TX descriptor `rxdes3`/`txdes3` store kernel pointers in `unsigned int`; that is unsafe on systems where pointers do not fit in 32 bits.
- RX supports only single-segment packets, so multi-segment frames are dropped and accounted as length errors.
- TX maps only `skb_headlen()` and does not support skb fragments.
- The reset routine contains a fixed delay after the reset bit clears, indicating hardware completion is not directly observable.
- Interrupt handling disables all device interrupts until NAPI completion, so missed completion or budget behavior can affect latency.

## Test/Build Signals
Build coverage requires `ftmac100.h`, platform networking, DMA, MII, and OF match support to compile cleanly. Useful runtime signals are successful `register_netdev()`, the probe log showing IRQ and mapped base, ethtool link-setting operations through MII, NAPI RX/TX progress counters, and absence of reset/MDIO timeout messages.
