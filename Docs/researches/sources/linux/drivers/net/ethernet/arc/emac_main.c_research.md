# Research: sources/linux/drivers/net/ethernet/arc/emac_main.c

## Purpose
This file implements the shared ARC EMAC net_device driver core. It handles PHY link adjustment, NAPI polling, interrupt handling, RX/TX descriptor rings, DMA mapping, packet filtering, MAC address programming, device open/stop/restart, probe, remove, ethtool operations, and module metadata.

## Important APIs/Data Structures
Important netdev callbacks are `arc_emac_open`, `arc_emac_stop`, `arc_emac_tx`, `arc_emac_set_address`, `arc_emac_stats`, and `arc_emac_set_rx_mode`, collected in `arc_emac_netdev_ops`. Ettool callbacks are in `arc_emac_ethtool_ops`. Exported platform-facing APIs are `arc_emac_probe` and `arc_emac_remove`. The file operates on `struct arc_emac_priv`, `struct arc_emac_bd`, and `struct buffer_state`.

## Control Flow
Probe parses PHY, registers, IRQ, and clock data from device tree, validates the hardware ID, clears interrupt state, requests IRQ, sets the MAC address, allocates coherent RX/TX descriptor rings, probes MDIO, connects the PHY, adds NAPI, and registers the netdev. Open allocates/maps RX buffers, initializes rings and filters, enables interrupts and MAC, starts PHY and queue. Interrupts acknowledge status and schedule NAPI. NAPI cleans TX, accounts missed RX, receives packets up to budget, re-enables interrupts, and checks for RX stalls. TX maps an skb, programs one descriptor, advances the ring, and kicks polling. Stop disables NAPI, PHY, interrupts, MAC, and frees mapped buffers.

## Dependencies
The file depends on Linux netdevice, DMA, interrupt, NAPI, PHYLIB, OF, MDIO, CRC32 multicast hashing, and the register/descriptor definitions in `emac.h`. It calls `arc_mdio_probe` and `arc_mdio_remove` from the companion MDIO object.

## Integration Points
Platform glue allocates/configures a net_device and calls exported `arc_emac_probe`; removal calls `arc_emac_remove`. PHYLIB calls `arc_emac_adjust_link`. The networking stack drives netdev operations and ethtool operations.

## Risks
RX open has partial-allocation error paths that return before freeing buffers allocated earlier in the loop. The driver uses a fixed 1536-byte RX buffer and assumes packets are not chained. DMA addresses are written through `cpu_to_le32`, so high DMA addresses may be unsafe without platform constraints. RX stall restart is heuristic and can drop packets. MAC address changes are rejected while running.

## Test/Build Signals
Build with `CONFIG_ARC_EMAC_CORE` validates core symbols. Runtime signals include successful probe and netdev registration, PHY link changes updating duplex/speed, TX/RX traffic through NAPI, multicast filter behavior, clean stop/remove, and no DMA mapping errors under traffic.
