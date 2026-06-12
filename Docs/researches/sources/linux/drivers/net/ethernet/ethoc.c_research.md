# Research: sources/linux/drivers/net/ethernet/ethoc.c

## Purpose
`ethoc.c` is a platform driver for the OpenCores Ethernet MAC. It manages memory-mapped MAC registers, an on-chip or coherent-memory buffer descriptor ring, MDIO/PHY attachment, NAPI RX/TX processing, ethtool register/ring controls, and basic netdev operations.

## Important APIs/Data Structures
- `struct ethoc` holds register mappings, endian mode, descriptor counts and indices, buffer virtual addresses, netdev, NAPI, MDIO bus, clock, PHY selection, and link state.
- `struct ethoc_bd` represents the hardware descriptor with status and buffer address.
- `ethoc_netdev_ops` implements open, stop, MII ioctl, MAC address, RX mode, MTU, TX timeout, and start_xmit.
- `ethoc_ethtool_ops` exposes register dump, ring parameters, link settings, and timestamp info.
- `ethoc_probe()` and `ethoc_remove()` bind the `opencores,ethoc` platform device.

## Control Flow
Probe allocates the netdev, maps control and buffer memory or allocates coherent buffer memory, determines endian mode, splits available buffers into TX and RX rings, resolves MAC address, configures the MII clock, registers an MDIO bus, connects a PHY, initializes netdev/NAPI state, and registers the interface. Open requests the IRQ, enables NAPI, initializes descriptors, resets/enables the MAC, starts the queue, and starts the PHY. Interrupts acknowledge pending sources, count busy drops, mask TX/RX interrupts, and schedule NAPI. NAPI drains RX descriptors into skbs, completes TX descriptors, and re-enables interrupts. Stop disables NAPI, PHY, MAC, IRQ, and queue.

## Dependencies
- Platform resources provide register memory, optional packet buffer memory, and IRQ.
- Optional platform data and device tree provide endian mode, MAC address, PHY ID, and clock frequency.
- Linux PHYLIB, MDIO, NAPI, skb, ethtool, and DMA coherent allocation APIs.
- `net/ethoc.h` supplies platform data definitions.

## Integration Points
- Device tree compatible is `opencores,ethoc`.
- MDIO bus is registered as `ethoc-mdio`, then the driver connects either a configured PHY ID or the first PHY.
- Ring parameters can be changed through ethtool, causing ring reinitialization when running.
- Multicast and promiscuous settings program MAC mode and hash registers.

## Risks
- TX/RX buffers are fixed-size `ETHOC_BUFSIZ` chunks; oversize frames are dropped and jumbo MTU is not implemented.
- The driver masks interrupts and rechecks descriptors to avoid lost edge/level events; changes in that sequence can miss packets or completions.
- Ring resizing while running disables TX/RX and IRQs and requires careful synchronization with the interrupt line.
- Some reset and suspend/resume paths are placeholders or return `-ENOSYS`.
- Endianness is selected from platform data or device tree and affects all register and descriptor accesses.

## Test/Build Signals
- Build coverage needs the OpenCores Ethernet driver and PHYLIB/MDIO support.
- Probe logs and successful `register_netdev()` indicate resource, MDIO, and PHY setup worked.
- Runtime checks should cover RX/TX traffic, IRQ/NAPI polling, ethtool register dump, ethtool ring get/set, multicast/promiscuous mode, PHY link changes, and random-MAC fallback.
