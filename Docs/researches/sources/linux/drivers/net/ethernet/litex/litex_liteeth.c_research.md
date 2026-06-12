# Research: sources/linux/drivers/net/ethernet/litex/litex_liteeth.c

## Purpose
This file implements a compact platform Ethernet driver for the LiteX LiteEth soft MAC. It uses device-tree resources for MAC registers and packet buffer memory, handles simple interrupt-driven TX/RX slot management, and registers a standard Ethernet netdev.

## Important APIs/Data Structures
- `struct liteeth` stores MAC MMIO base, netdev/device pointers, slot size, TX/RX slot counts, current slot indices, and packet buffer bases.
- Register macros describe LiteEth writer/RX and reader/TX control, event, length, slot, and error registers.
- `liteeth_netdev_ops` provides open, stop, stats64, and start-xmit callbacks.
- `liteeth_of_match` binds compatible `litex,liteeth`.

## Control Flow
`liteeth_probe()` allocates a managed Ethernet netdev, allocates per-CPU software stats, obtains the platform IRQ, maps named `mac` and `buffer` resources, reads optional slot count/size properties, splits the shared buffer into RX slots followed by TX slots, loads a device-tree MAC address or creates a random one, and registers the netdev. `liteeth_open()` clears pending writer/reader events, requests the IRQ, enables event interrupts, marks carrier on, and starts the queue. `liteeth_stop()` stops queue/carrier, disables events, and frees the IRQ.

RX is handled inside `liteeth_interrupt()` when writer events are pending. `liteeth_rx()` reads the completed RX slot and length, drops invalid lengths, allocates an skb, copies data from MMIO buffer space, sets protocol, updates software RX stats, and submits via `netif_rx()`. TX checks `LITEETH_READER_READY`, stops the queue if not ready, drops oversize packets beyond `slot_size`, copies skb data into the current TX slot, writes slot/length/start registers, updates stats, advances the slot, and frees the skb. Reader events wake a stopped TX queue.

## Dependencies
- Linux etherdevice, interrupt, LiteX MMIO accessor, module, OF net, and platform device APIs.
- Device tree compatible `litex,liteeth`, named resources `mac` and `buffer`, one IRQ, and optional `litex,rx-slots`, `litex,tx-slots`, and `litex,slot-size` properties.
- Requires `OF` and `HAS_IOMEM` through Kconfig.

## Integration Points
- Built from the LiteX Makefile when `CONFIG_LITEX_LITEETH` is selected.
- Registers a platform driver named `liteeth`.
- Integrates with Linux network stats through `dev_sw_netstats_*()` and `ndo_get_stats64`.
- Uses `of_get_ethdev_address()` for firmware-provided MAC addresses.

## Risks
- RX processing handles one packet per writer interrupt event; heavy RX bursts may rely on repeated interrupts rather than draining all pending slots.
- Packet data is copied with MMIO `memcpy_fromio()`/`memcpy_toio()`, so slot sizing and buffer layout must match the LiteX hardware design.
- There is no PHY/link management; carrier is forced on at open.
- Oversize RX validation is hard-coded to `len > 2048`, while TX uses `slot_size`, so non-default slot sizes may need careful validation.
- Queue stop/wake depends entirely on reader-ready events; missed events can stall TX.

## Test/Build Signals
- Build through `CONFIG_LITEX_LITEETH`.
- Probe should log IRQ, TX/RX slot counts, and slot size.
- Runtime checks should cover missing optional slot properties, random MAC fallback, open/stop IRQ lifecycle, TX busy/wakeup behavior, RX invalid-length drops, and bidirectional packet transfer on a LiteX design.
