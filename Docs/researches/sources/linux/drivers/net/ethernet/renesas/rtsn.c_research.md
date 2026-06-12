# Research: sources/linux/drivers/net/ethernet/renesas/rtsn.c

## Purpose
This file implements the single-port Renesas Ethernet-TSN platform driver. It handles descriptor allocation, AXI bus master setup, TSN MAC/RMAC initialization, MDIO registration, PHY link management, NAPI RX/TX processing, hardware timestamp configuration, Gen4 PTP clock integration, runtime PM, and netdev registration.

## Important APIs/Data Structures
`struct rtsn_private` is the central runtime object. It stores the netdev, platform device, MMIO base, Gen4 PTP state, clock/reset handles, descriptor BATs, TX/RX rings, skb arrays, ring indices, NAPI object, stats, MDIO bus, PHY interface/link/speed state, IRQ numbers, and hardware timestamp settings.

Important driver entry points are `rtsn_probe()`, `rtsn_remove()`, `rtsn_open()`, `rtsn_stop()`, `rtsn_start_xmit()`, `rtsn_poll()`, `rtsn_irq()`, `rtsn_hwtstamp_get()`, `rtsn_hwtstamp_set()`, and `rtsn_get_ts_info()`. Hardware helpers include `rtsn_read()`, `rtsn_write()`, `rtsn_modify()`, `rtsn_reg_wait()`, `rtsn_change_mode()`, `rtsn_axibmi_init()`, `rtsn_mhd_init()`, and `rtsn_rmac_init()`.

## Control Flow
Probe allocates a multi-queue Ethernet device with one TX and one RX queue, obtains the device clock and reset control, maps the `tsnes` MMIO resource, maps the `gptp` MMIO resource, allocates Gen4 PTP state, parses PHY mode, enables runtime PM, adds NAPI, picks a MAC address from DT, hardware, or a random fallback, sets a 32-bit DMA mask, registers the PTP clock, registers an MDIO bus, and registers the netdev.

Open enables NAPI, calls `rtsn_init()`, starts the PHY, and starts the netdev queue. `rtsn_init()` allocates descriptor BATs, allocates and formats TX/RX chains, resets and initializes hardware, connects the PHY, and requests RX/TX IRQs. Stop stops the PHY, disables NAPI, moves hardware to disabled mode, frees IRQs, disconnects PHY, and frees descriptor resources.

The hardware initialization path resets the block, enters config mode, programs AXI descriptor BAT addresses, enables data IRQs, programs TX/RX MHD filters, writes MAC address and PHY interface/speed into RMAC registers, verifies link state, and transitions to operation mode.

TX accepts packets that fit one descriptor, pads to minimum Ethernet length, maps the skb, fills one extended descriptor, marks TX timestamp requests with a tag and `TXC`, exposes the descriptor with `DT_FSINGLE | D_DIE`, advances `cur_tx`, and kicks `TRCR0`. RX walks completed descriptors until the budget or an empty descriptor, unmaps the buffer, optionally reads the descriptor timestamp, builds protocol metadata, sends to GRO, updates stats, then refills descriptors with new SKBs.

IRQ handling shares one handler for TX and RX IRQs. It checks data status, clears status bits, disables data IRQs, and schedules NAPI. Polling reclaims RX and TX, wakes the queue, and re-enables IRQs when the budget is not exhausted.

## Dependencies
The file depends on Linux netdev, NAPI, DMA mapping, platform, OF, OF MDIO, OF net, PHY, reset, clock, runtime PM, ethtool, hardware timestamping, and spinlock APIs. It includes local register and descriptor definitions from `rtsn.h` and Gen4 PTP helpers from `rcar_gen4_ptp.h`.

## Integration Points
The OF match table binds `renesas,r8a779g0-ethertsn`. Device tree must provide `tsnes` and `gptp` memory resources, `rx` and `tx` IRQs, PHY mode, `phy-handle`, and an `mdio` child for MDIO registration. Netdev operations expose open/stop/transmit/stats/ioctl/MAC-address/hwtstamp hooks, while ethtool exposes link settings and PHC timestamp information.

The driver uses `rcar_gen4_ptp_register()` for the PHC and reports `rcar_gen4_ptp_clock_index()` through `get_ts_info`. TX timestamps are approximated by reading the PHC during TX reclaim, while RX timestamps come from RX descriptors.

## Risks
The driver only supports one TX chain and one RX chain, with fixed 1024-entry rings. TX drops packets larger than the `TX_DS` field and does not support scatter-gather. Descriptor DMA addresses are stored in 32-bit descriptor fields, so the 32-bit DMA mask is required.

Mode transitions can be called while holding the spinlock, so the wait path uses busy delays rather than sleeping. RX refill failures leave descriptors unrefilled until a later poll. `rtsn_get_data_irq_status()` ORs in the TX/RX status bits while reading status, which makes IRQ status handling especially sensitive to register semantics.

## Test/Build Signals
Build coverage requires `rtsn.h`, `rcar_gen4_ptp.h`, and network/PHY/MDIO timestamp infrastructure. Probe should register an MDIO bus, PHC, and netdev with a valid MAC address. Runtime signals include successful reset and config/operation mode transitions, TX/RX IRQ delivery, NAPI budget completion, PHY link changes updating MPIC speed fields, `ethtool -T` showing hardware timestamp support, and clean open/stop/remove without descriptor leaks.
