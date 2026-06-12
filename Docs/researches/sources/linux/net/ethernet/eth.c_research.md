# Research: sources/linux/net/ethernet/eth.c

## Purpose
This file implements generic Ethernet device support for the networking core: Ethernet header construction and parsing, Ethernet defaults for `struct net_device`, GRO offload hooks for Ethernet-in-Ethernet traffic, and platform/firmware/NVMEM MAC address discovery helpers. It is shared infrastructure used by Ethernet drivers rather than a single driver.

## Important APIs and Data Structures
Key exported APIs include `eth_header()`, `eth_type_trans()`, `eth_get_headlen()`, `eth_mac_addr()`, `eth_validate_addr()`, `ether_setup()`, `alloc_etherdev_mqs()`, `eth_gro_receive()`, `eth_gro_complete()`, `eth_platform_get_mac_address()`, `nvmem_get_mac_address()`, `fwnode_get_mac_address()`, and `device_get_ethdev_address()`. `eth_header_ops` wires Ethernet header callbacks into `net_device`. `eth_packet_offload` registers TEB GRO callbacks. The important data structures are `struct ethhdr`, `struct sk_buff`, `struct net_device`, `struct neighbour`, `struct hh_cache`, and firmware/device nodes used for MAC discovery.

## Control Flow
Transmit header generation goes through `eth_header()`, which pushes `ETH_HLEN`, fills protocol/length, source MAC, and either destination MAC or a negative length hint requiring neighbour resolution. Receive classification uses `eth_type_trans()`: attach the skb to the device, pull the Ethernet header, derive packet type, special-case DSA, and distinguish Ethernet II from 802.2/802.3 frames. Device setup flows through `alloc_etherdev_mqs()` into `alloc_netdev_mqs()` with `ether_setup()` as the initializer. GRO handling validates matching Ethernet headers across candidate packets, strips the Ethernet header, delegates to protocol GRO callbacks, and completes through matching protocol completion callbacks. MAC address helpers try firmware properties, architecture hooks, NVMEM cells, or fwnode properties, then copy valid addresses into the netdev.

## Dependencies
The file depends on core networking headers, flow dissector/GRO helpers, ARP/neighbour infrastructure, DSA detection, firmware property APIs, OF helpers, NVMEM consumers, and `net_device` configuration APIs. It exports symbols for drivers and core networking users.

## Integration Points
Ethernet drivers typically rely on `ether_setup()` through `alloc_etherdev*()` and may use the MAC address helper family during probe. The neighbour subsystem uses `eth_header_cache()` and `eth_header_cache_update()`. The receive path uses `eth_type_trans()` to set `skb->protocol`. GRO registration occurs at `fs_initcall()` via `dev_add_offload()`.

## Risks
Header parsing must handle short/skb-linear assumptions defensively; `eth_get_headlen()` explicitly guards short frames. MAC address selection is order-sensitive and must reject invalid all-zero or malformed addresses. GRO code must preserve checksum state and `same_flow` semantics. Header cache publication uses release ordering on `hh_len`; changing that can break lockless consumers.

## Test and Build Signals
Build coverage comes from `net/ethernet/eth.o` in the kernel networking build and exported-symbol users. Runtime signals include successful Ethernet driver registration, valid `ip link` MAC display, packet receive protocol classification, neighbour output correctness, and GRO tests/traffic with Ethernet tunnel protocol `ETH_P_TEB`.
