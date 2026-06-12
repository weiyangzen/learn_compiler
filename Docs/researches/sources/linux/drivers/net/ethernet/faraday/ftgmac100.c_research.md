# Research: sources/linux/drivers/net/ethernet/faraday/ftgmac100.c

## Purpose
`ftgmac100.c` is the Faraday FTGMAC100 Gigabit Ethernet platform driver, with Aspeed AST2400/AST2500/AST2600 variants and optional NCSI support. It manages descriptor rings, DMA buffers, PHY/MDIO or fixed/NCSI links, interrupts, NAPI, checksum/VLAN offloads, multicast filtering, pause settings, reset recovery, and netdev registration.

## Important APIs/Data Structures
- `struct ftgmac100` stores mapped registers, MAC variant, RX/TX descriptor rings, skb arrays, ring sizes, scratch RX buffer, netdev/NAPI/reset work, MDIO bus, clocks, reset control, NCSI device, link state, multicast hash, pause settings, and feature flags.
- `ftgmac100_netdev_ops` implements open, stop, xmit, MAC address, validation, PHY ioctl, TX timeout, RX mode, features, netpoll, and NCSI VLAN hooks.
- `ftgmac100_ethtool_ops` exposes driver info, link settings, ring parameters, and pause parameters.
- RX/TX descriptors are `struct ftgmac100_rxdes` and `struct ftgmac100_txdes` from the header.
- `ftgmac100_reset_task` performs asynchronous reset and ring reinitialization.

## Control Flow
Probe reads match data, maps MMIO, allocates the netdev, initializes private state, obtains or generates a MAC address, sets descriptor end-of-ring masks based on variant, registers MDIO for supported variants, connects PHY/fixed/NCSI links from device tree, obtains optional reset and clocks, applies AST2600 test-mode settings, sets default ring sizes and hardware features, then registers the netdev. Open allocates descriptor rings and scratch buffer, initializes link speed defaults, resets/configures the MAC, adds NAPI, requests IRQ, initializes rings/RX buffers, starts hardware, enables interrupts, and starts PHY or NCSI. IRQ clears status, counts abnormal errors, schedules reset on AHB errors, masks interrupts, and schedules NAPI. NAPI cleans TX, receives packets, restarts MAC after overflow, and re-enables interrupts only after checking descriptors for raced work. Stop disables interrupts, queue, NAPI, PHY/NCSI, hardware, IRQ, buffers, and rings.

## Dependencies
- Platform MMIO and IRQ resources plus OF compatible data for Faraday and Aspeed variants.
- PHYLIB, fixed PHY, MDIO, optional NCSI, clocks, reset controls, DMA mapping, CRC32 multicast hashing, VLAN helpers, and IP checksum helpers.
- Register and descriptor bit definitions from `ftgmac100.h`.

## Integration Points
- Device tree compatibles include `faraday,ftgmac100`, `aspeed,ast2400-mac`, `aspeed,ast2500-mac`, and `aspeed,ast2600-mac`.
- Device tree may provide `use-ncsi`, fixed link, `phy-handle`, `mdio` child node, `no-hw-checksum`, clocks, reset, and MAC address.
- EtHTool ring changes update pending ring sizes and schedule reset while running.
- Link changes from PHY call `ftgmac100_adjust_link()`, which updates speed/duplex/pause and resets the MAC.
- NCSI mode registers an NCSI device and a fixed PHY, and uses NCSI VLAN netdev hooks.

## Risks
- Reset paths take RTNL, PHY, and MDIO locks in a fixed order; link-change code temporarily drops the PHY lock to avoid deadlock.
- RX allocation failure uses a scratch DMA buffer; packet processing must handle descriptors without skbs.
- TX descriptors can represent skb heads and fragments; DMA error cleanup must avoid double-freeing the skb.
- Hardware checksum support is disabled for AST2400 and AST2600 NCSI due to known limitations.
- AST variants use different end-of-ring bits and MDIO behavior; wrong match data breaks descriptor walking or PHY access.
- Interrupt re-enable logic must clear latched RX/TX bits and recheck descriptors to avoid missed work.

## Test/Build Signals
- Build with `CONFIG_FTGMAC100` plus PHYLIB, FIXED_PHY, CRC32, and optional NCSI.
- Runtime checks include probe registration, PHY attach or NCSI startup, link up/down resets, RX/TX with fragments, checksum offload, VLAN RX/TX, multicast/promiscuous modes, ethtool ring resize, pause parameter changes, TX timeout reset, and AHB-error reset handling.
- Variant coverage should include Faraday, AST2400, AST2500, AST2600, normal PHY, fixed link, and NCSI device tree paths.
