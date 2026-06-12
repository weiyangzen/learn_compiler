# Research: sources/linux/drivers/net/ethernet/toshiba/ps3_gelic_net.h

## Purpose
- Defines the shared PS3 GELIC Ethernet/wireless hardware contract: descriptor counts/layouts, interrupt bits, DMA status/command values, LV1 net-control command IDs, VLAN indices, port IDs, and shared card/port data structures.
- Declares the core GELIC functions reused by the Ethernet implementation and companion wireless implementation.

## Important APIs/Data Structures
- `GELIC_NET_RX_DESCRIPTORS`, `GELIC_NET_TX_DESCRIPTORS`, MTU/frame limits, RX alignment, checksum default, watchdog timeout, and multicast limits define core ring and netdev sizing.
- Interrupt masks such as `GELIC_CARD_RXINT`, `GELIC_CARD_TXINT`, `GELIC_CARD_WLAN_EVENT_RECEIVED`, and `GELIC_CARD_WLAN_COMMAND_COMPLETED` identify virtual interrupt status bits from the hypervisor.
- `struct gelic_hw_regs` is the packed big-endian hardware descriptor layout; `struct gelic_descr` adds DMA mapping, skb, and software links.
- `struct gelic_card` holds NAPI, per-port netdev pointers, PS3 bus device, VLAN IDs, descriptor chains, TX lock/progress flag, timeout work, user count, link mode/status, IRQ, and flexible descriptor storage.
- `struct gelic_port` is per-netdev private data and points back to the shared card while allowing per-port private payload after `priv[]`.
- Inline helpers convert among netdev, port, card, PS3 device, bus/device IDs, and per-port private memory.

## Control Flow
- The header itself has no executable flow, but it encodes the state transitions used by implementation files: descriptors move among card-owned, complete/buffer-full, force-end/error, and not-in-use states.
- LV1 command enums define how implementation code queries MAC address, port status, VLAN IDs, channel data, Wake-on-LAN, and wireless command/event channels.
- Port type and VLAN enums let RX/TX paths map frames between the physical GELIC card and logical Ethernet/wireless netdevs.

## Dependencies
- Requires kernel networking, DMA, skb, NAPI, PS3 system-bus, and ethtool types included indirectly or by implementation files.
- Its constants are consumed by `ps3_gelic_net.c` and `ps3_gelic_wireless.c`; wireless structures are intentionally kept in `ps3_gelic_wireless.h`.
- Uses big-endian descriptor fields because the GELIC hardware/hypervisor descriptor ABI is endian-specific.

## Integration Points
- Exported prototypes include shared card up/down, interrupt masking, Ethernet netdev open/stop/xmit/multicast/TX-timeout setup, ethtool driver info, and optional netpoll.
- `port_priv()` allows wireless to place `struct gelic_wl_info` after `struct gelic_port` in `alloc_etherdev()` private data.
- `GELIC_PORT_MAX` fixes the two-port card model used by both Ethernet and wireless code.

## Risks
- Changing descriptor sizes, alignment, or field order can break DMA and PS3 hypervisor assumptions; `struct gelic_descr` alignment and `struct gelic_card` flexible array placement are especially sensitive.
- Interrupt bit definitions are shared with LV1 status values; wrong masks can cause lost RX/TX completion or unserviced wireless command/event interrupts.
- The inline casts assume every registered GELIC netdev uses `struct gelic_port` as its private prefix.
- Frame and MTU constants must remain compatible with RX buffer allocation, VLAN insertion, and hardware maximum frame size.

## Test/Build Signals
- Compile errors in GELIC implementation files are the main signal for prototype or type drift.
- Runtime validation comes from successful probe descriptor setup, clean Ethernet and wireless netdev registration, working carrier/link reporting, and absence of descriptor status or DMA alignment errors.
- Static checks should pay attention to packed/big-endian accesses, flexible array sizing, and netdev private-data casts.
