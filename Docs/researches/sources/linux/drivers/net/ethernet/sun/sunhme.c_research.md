# Research: sources/linux/drivers/net/ethernet/sun/sunhme.c

## Purpose
This file implements the Sun Happy Meal Ethernet 10/100 driver for SBUS and PCI/CheerIO devices, including Quattro/QFE four-port cards. It manages device probing, register mapping, PHY/MIF access, auto-negotiation, DMA descriptor rings, interrupt handling, RX/TX paths, multicast filtering, ethtool operations, and module registration.

## Important APIs/Data Structures
The runtime object is `struct happy_meal` from `sunhme.h`, with `struct quattro` grouping QFE ports. The driver exposes netdev operations through `hme_netdev_ops`: open, stop, start_xmit, tx_timeout, get_stats, set_rx_mode, set_mac_address, and validate_addr. Ettool operations include driver info, link state, and link settings get/set.

Major internal APIs include MIF bit-bang/frame access (`happy_meal_bb_read`, `happy_meal_bb_write`, `happy_meal_tcvr_read`, `happy_meal_tcvr_write`), link management (`happy_meal_begin_auto_negotiation`, `happy_meal_timer`, `set_happy_link_modes`), hardware setup (`happy_meal_init`, `happy_meal_stop`, TX/RX reset helpers), datapath functions (`happy_meal_rx`, `happy_meal_tx`, `happy_meal_start_xmit`), and probe helpers for SBUS/PCI plus MAC address discovery.

## Control Flow
Module initialization registers SBUS and/or PCI drivers depending on build configuration. Probe allocates a netdevice, initializes `struct happy_meal`, discovers Quattro slot state, maps global/TX/RX/BigMAC/MIF registers, chooses accessors for SBUS versus PCI, initializes MAC address and feature flags, allocates the coherent descriptor page, sets default PHY advertisement, and registers the netdevice.

Opening the device requests the shared IRQ and calls `happy_meal_init` under `happy_lock`. Initialization stops DMA/MAC units, initializes RX/TX rings, selects MIF frame or bit-bang mode, detects the transceiver, resets the PHY, configures BigMAC registers, loads MAC/hash filters, sets descriptor ring pointers, configures burst sizes and interrupts, enables TX/RX DMA and MAC, and starts auto-negotiation.

The interrupt handler reads and latches global status, handles fatal errors through `happy_meal_is_not_so_happy`, reclaims completed TX descriptors, and processes RX descriptors. TX maps the head and fragments into descriptors, writes the first descriptor last for fragmented SKBs, kicks ETX, and wakes/stops the net queue based on ring availability. RX either copies small frames or swaps in a fresh SKB for large frames, consumes hardware checksums, returns descriptors to hardware, and submits packets with `netif_rx`.

## Dependencies
The file depends on Linux PCI, platform/SBUS, Open Firmware, DMA mapping, netdevice, ethtool, skbuff, CRC multicast hashing, MII constants, timers, random bytes for fallback MACs, and the register/descriptor definitions in `sunhme.h`. It conditionally supports both CONFIG_SBUS and CONFIG_PCI and has endian-specific descriptor accessors for mixed SBUS/PCI builds.

## Integration Points
The driver binds OF nodes named `SUNW,hme`, `SUNW,qfe`, or `qfe`, and PCI devices matching Sun Happy Meal IDs. It integrates with the kernel networking stack through netdev operations and ethtool, with PHY configuration through MII register accesses, and with QFE hardware through shared `struct quattro` bookkeeping.

## Risks
The code carries many hardware ordering requirements: descriptor address must be written before ownership, fragmented TX must publish the first descriptor last, and MAC TX/RX config bits must be disabled and polled before changing mode. Error recovery often resets the whole device, so reset paths must preserve rings, timers, and queue state. Quattro grouping depends on correct slot accounting and cleanup. The RX path can drop a whole descriptor cycle during memory pressure. Mixed SBUS/PCI builds rely on the correct read/write accessor table.

## Test/Build Signals
Build signals are CONFIG_SBUS and/or CONFIG_PCI coverage for `sunhme`. Runtime tests should cover PCI and SBUS probe, QFE four-port discovery, open/close IRQ lifecycle, PHY auto-negotiation and forced ethtool modes, TX with fragmented and checksum-partial SKBs, RX copy and buffer-swap paths, multicast/promiscuous filter updates, timeout reset, and fatal interrupt reset recovery.
