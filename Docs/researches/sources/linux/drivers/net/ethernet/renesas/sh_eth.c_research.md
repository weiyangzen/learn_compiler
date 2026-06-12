# Research: sources/linux/drivers/net/ethernet/renesas/sh_eth.c

## Purpose
This file implements the Renesas SuperH Ethernet and GETHER platform driver for multiple SuperH, R-Car, and RZ SoCs. It abstracts several register layouts, manages E-DMAC descriptor rings, MAC reset/configuration, MDIO bit-bang access, PHY link adjustment, NAPI RX, TX completion, ethtool controls, TSU multicast/VLAN filtering, Wake-on-LAN, runtime PM, and platform/OF probing.

## Important APIs/Data Structures
The central private state is `struct sh_eth_private` from `sh_eth.h`, which stores platform data, SoC capability data, register offsets, MMIO bases, rings, skb arrays, NAPI, MDIO bus, PHY state, interrupt state, port id, VLAN filter count, and WoL flags.

`struct sh_eth_cpu_data` describes per-SoC behavior: reset callbacks, duplex/rate callbacks, register layout type, interrupt masks, FIFO defaults, error masks, and feature flags such as TSU, RX checksum, register presence, hardware byte swap, dual-port operation, and MagicPacket support. This file defines the SoC tables and fills defaults through `sh_eth_set_default_cpu_data()`.

Important netdev hooks are `sh_eth_open()`, `sh_eth_close()`, `sh_eth_start_xmit()`, `sh_eth_get_stats()`, `sh_eth_set_rx_mode()`, `sh_eth_tx_timeout()`, `sh_eth_change_mtu()`, `sh_eth_set_features()`, and the TSU VLAN hooks in `sh_eth_netdev_ops_tsu`. Important hardware helpers include `sh_eth_read()`, `sh_eth_write()`, `sh_eth_modify()`, `sh_eth_dev_init()`, `sh_eth_dev_exit()`, `sh_eth_ring_init()`, `sh_eth_ring_format()`, `sh_eth_rx()`, and `sh_eth_interrupt()`.

## Control Flow
Probe allocates a netdev, enables runtime PM, gets the IRQ and MMIO resource, parses platform data or DT data, selects SoC data from platform id or OF match data, selects the register-offset table, initializes feature flags and netdev ops, obtains a MAC address, maps and initializes TSU resources when supported, initializes RMII mode where required, registers the bit-bang MDIO bus, adds NAPI, registers the netdev, and enables wake capability for MagicPacket-capable hardware.

Open gets runtime PM, enables NAPI, requests the IRQ, allocates RX/TX rings, resets and initializes hardware, connects and starts the PHY, starts the queue, and marks the device opened. Close stops the queue, disables interrupt re-enable, synchronizes IRQ/NAPI, disables interrupts, stops and resets hardware, stops and disconnects PHY, frees the IRQ and rings, clears opened state, and drops runtime PM.

Initialization resets hardware through the selected SoC callback, formats rings, programs endian/swap mode, FIFO and DMA settings, frame length, interrupt masks, ECMR TX/RX/duplex/checksum bits, SoC-specific rate, MAC address, pause/mask registers, and starts RX DMA.

RX NAPI drains descriptors whose `RD_RACT` bit is clear, handles descriptor error bits, unmaps buffers, optionally software-swaps packet data, applies RX checksum completion, passes packets up, refills descriptors, and restarts RX DMA if it stopped. TX maps one skb to one descriptor, optionally software-swaps data, sets `TD_TACT`, advances `cur_tx`, and starts TX DMA. TX completion is reclaimed from interrupts, timeout recovery, close, and ring reconfiguration.

TSU logic manages a 32-entry CAM used for multicast filtering and one VLAN tag filter per port. Ettool operations expose register dumps, message level, ring sizing, private queue stats, link settings, and WoL controls.

## Dependencies
The file depends on Linux netdev, NAPI, DMA mapping, platform, OF/OF net/OF MDIO, PHY, MDIO bit-bang, PM runtime, sleep PM, ethtool, VLAN, interrupt, spinlock, and I/O APIs. It includes public platform data from `<linux/sh_eth.h>` and local register/descriptor definitions from `sh_eth.h`.

## Integration Points
The OF table binds many Renesas compatibles such as `renesas,ether-r8a7790`, `renesas,ether-r8a7794`, `renesas,gether-r8a77980`, `renesas,ether-r7s72100`, and generic R-Car generation compatibles. Platform IDs cover older SH devices such as `sh7619-ether`, `sh7724-ether`, and `sh7757-gether`.

The driver registers an MDIO bus using the MAC `PIR` register, connects to a PHY through DT `phy-handle` or legacy platform data, and exposes PHY link settings through ethtool. TSU-capable devices use a second MMIO resource and special netdev ops for VLAN CTAG filtering.

## Risks
The file supports many SoC variants through sparse register-offset arrays and capability flags. Missing or wrong flags can cause `WARN_ON()` invalid register accesses or incorrect interrupt/reset behavior. Ring resizing while the interface is running has a careful IRQ/NAPI/device-detach sequence; changing the order risks races with interrupts or DMA.

Hardware has mixed endian/swap behavior, and software byte swapping touches aligned packet memory when hardware swap is unavailable. RX descriptor status bit locations differ for some SoCs when `csmr` is set. TSU CAM operations use busy polling and shared dual-port state, so multicast/VLAN filtering can degrade to all-multicast if the CAM fills or times out. WoL suspend keeps only ECI interrupts enabled and reopens the device during restore, which makes open/close correctness part of resume reliability.

## Test/Build Signals
Build coverage requires `sh_eth.h`, `<linux/sh_eth.h>`, OF match data under `CONFIG_OF`, and MDIO bit-bang support. Probe should log base address, MAC, and IRQ after MDIO and netdev registration. Runtime signals include successful PHY attach, RX/TX traffic, NAPI RX interrupt masking and re-enable, ethtool register dump length matching active registers, ringparam changes succeeding while running, TSU multicast/VLAN filter behavior, RX checksum toggling, TX timeout recovery, and suspend/resume with and without WoL.
