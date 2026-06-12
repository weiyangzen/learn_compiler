# Research: sources/linux/include/xen/interface/io/netif.h

## Purpose
This header defines the Xen paravirtual network frontend/backend ABI. It covers XenStore feature negotiation, transmit and receive rings, optional control ring for hashing and queue steering, GSO/checksum/multicast/XDP metadata, and response status values.

## Important APIs/Data Structures
Feature constants include `XEN_NETIF_NR_SLOTS_MIN` and `XEN_NETIF_MAX_XDP_HEADROOM`. Control-ring structs are `xen_netif_ctrl_request` and `xen_netif_ctrl_response`, with `XEN_NETIF_CTRL_TYPE_*`, hash type, algorithm, and status constants. Data-plane structs include `xen_netif_tx_request`, `xen_netif_extra_info`, `xen_netif_tx_response`, `xen_netif_rx_request`, and `xen_netif_rx_response`. `DEFINE_RING_TYPES` creates `xen_netif_ctrl`, `xen_netif_tx`, and `xen_netif_rx` rings. Optional `xen_netif_toeplitz_hash` is compiled when `XEN_NETIF_DEFINE_TOEPLITZ` is defined.

## Control Flow
Frontend and backend negotiate checksum, GSO, split event channels, multiqueue, multicast control, XDP headroom, and control-ring support through XenStore. The frontend grants transmit buffers and receive buffers; backend consumes TX descriptors and fills RX responses. Extra-info descriptors extend packet metadata. Control requests configure hash algorithm, flags, key, and mapping table.

## Dependencies
It includes `ring.h` and `grant_table.h`. It depends on event-channel notifications and XenStore configuration for queue setup and optional features.

## Integration Points
It integrates with grant-table page sharing, network driver queue selection, checksum/GSO offloads, multicast filtering, XDP receive headroom, and generic ring notification hold-off.

## Risks
Packet format differs between TX and RX multi-fragment packets; size reconstruction differs by direction. Extra-info descriptors overlay normal slots and have compatibility constraints. Multiqueue XenStore inconsistencies may prevent backend connection. Hash keys and mapping grants must remain valid until responses are processed.

## Test/Build Signals
Build signals include ring type generation and optional Toeplitz compilation. Runtime tests should cover single and multi-fragment packets, checksum/GSO flags, extra-info chains, split event channels, multiqueue setup, control-ring hash configuration, and invalid feature negotiation.
