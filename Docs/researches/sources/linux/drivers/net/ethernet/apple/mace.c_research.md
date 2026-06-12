# Research: sources/linux/drivers/net/ethernet/apple/mace.c

## Purpose
Implements the macio PowerMac MACE Ethernet driver for Apple systems using the Am79C940 MACE controller with DBDMA. It manages device probing, reset, DBDMA RX/TX rings, interrupt processing, multicast filtering, address programming, and module registration.

## Important APIs/Data Structures
`struct mace_data` stores MMIO pointers for MACE and TX/RX DBDMA channels, command rings, SKB rings, ring indices, TX activity flags, chip revision, macio device, AAUI setting, timer, and spinlock. Netdev operations are provided by `mace_netdev_ops`, including open, stop, transmit, multicast, address, and address validation. The `port_aaui` module parameter influences port selection.

## Control Flow
`mace_init` registers a macio driver matched by Open Firmware. `mace_probe` maps resources, obtains MAC address data, initializes private command ring pointers, requests the main and DMA IRQs, configures `net_device`, and registers it. `mace_open` resets the chip, allocates RX SKBs, builds cyclic RX DBDMA commands, initializes TX commands, starts RX DMA, and enables the MAC. `mace_xmit_start` reserves a TX ring slot, fills DBDMA command fields, starts TX DMA when below `MAX_TX_ACTIVE`, and arms a timeout. Main interrupts process MACE status and TX completion, while RX DMA interrupts consume completed RX descriptors, validate appended receive status, allocate replacement SKBs, and pass good frames to `netif_rx`. Timeout recovery resets MAC/DMA and restarts outstanding work.

## Dependencies
Depends on macio, DBDMA, PowerPC MMIO/endian accessors, `mace.h` register definitions, timers, spinlocks, CRC multicast helpers, and Linux netdev APIs.

## Integration Points
Registers as `mace_driver` with OF match table `mace`. It integrates with netdev packet flow, IRQ handling, module parameters, and hardware address/multicast configuration.

## Risks
The driver uses old DMA address conventions and manual descriptor ring management. Hardware quirks include `BROKEN_ADDRCHG_REV`, TX bad-runt recovery, and port-selection ambiguity. Interrupt and timer paths share TX state, so incorrect locking can cause ring corruption or leaked SKBs.

## Test/Build Signals
Build requires the PowerMac macio MACE configuration. Runtime signals include successful probe registration, absence of IRQ/resource failures, packets delivered through RX DMA, TX queue wakeups after completion, multicast filter behavior, and no recurring "transmit timeout" or "xmtfs not valid" logs.
