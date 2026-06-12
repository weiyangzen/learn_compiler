# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/dwmac4_core.c

## Purpose
This file implements MAC operations for DWMAC4, DWMAC410, and DWMAC510-class cores. It covers core init, integrated PCS, interrupt enable/masking, link capability updates, RX/TX queue programming, MTL scheduling, CBS, address/filter handling, flow control, PMT, EEE/LPI, MAC/MTL debug stats, ARP offload, L3/L4 filters, loopback, source address insertion control, and setup.

## Important APIs/Data Structures
The main operation tables are `dwmac4_ops`, `dwmac410_ops`, and `dwmac510_ops`. `dwmac4_pcs_info` describes PCS offsets. `dwmac4_setup()` fills `mac_device_info` with DWMAC4 link caps, MDIO layout, filter sizes, and VLAN count. DWMAC410/510 tables extend the base callbacks with DWMAC5 PPS, safety, RX parser, and FPE hooks where applicable.

## Control Flow
Setup initializes the MAC metadata used by stmmac. Core init sets `GMAC_CORE_INIT`, programs the 1 us tick counter from `stmmac_clk`, enables default MAC interrupts, and initializes timestamp wait queues. Queue callbacks program RX queue enables, RX/TX priority maps, packet routing, MTL RX/TX algorithms, queue weights, DMA queue mapping, and CBS registers. Runtime callbacks handle filters, flow control, PMT, EEE, PCS and host interrupts, debug stats, loopback, ARP, and L3/L4 filters.

## Dependencies
The file depends on stmmac core structures, FPE, PCS and VLAN helpers, DWMAC4 register definitions, and DWMAC5 helper declarations. It uses Linux CRC/hash helpers, ethtool-facing stats, MMIO, clock, and polling infrastructure.

## Integration Points
The stmmac hardware setup path selects these operation tables based on Synopsys ID/core type. Netdev address-list changes, traffic-class configuration, queue setup, phylink/PCS events, EEE, WoL, ethtool stats, tc flower-like RX parser setup, FPE, and PTP PPS features all integrate through these callbacks.

## Risks
Queue programming touches many indexed registers and relies on correct queue/channel counts and `dwmac4_addrs` offsets. `dwmac4_update_caps()` disables half-duplex when multiple TX queues are used, so queue configuration affects advertised modes. LPI timer values can return `-ERANGE`. L3/L4 IPv6 filtering has hardware limitations around simultaneous source/destination matching.

## Test/Build Signals
Build signals are successful compilation with DWMAC4 and DWMAC5 helpers. Runtime signals include 10/100/1000/2500 link modes, queue routing and priority behavior, CBS/MTL scheduler programming, multicast/unicast/VLAN filtering, EEE and PMT interrupts, PCS events, ARP/L3/L4 offload tests, debug counter updates, and DWMAC510 safety/RXP/PPS callbacks when supported.
