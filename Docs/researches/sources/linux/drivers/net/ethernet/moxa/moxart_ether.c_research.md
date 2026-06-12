# Research: sources/linux/drivers/net/ethernet/moxa/moxart_ether.c

## Purpose
`moxart_ether.c` implements the platform Ethernet driver for MOXA ART SoCs using a fixed-size DMA descriptor ring model. It registers a netdev, maps the MAC registers, allocates coherent Tx/Rx descriptors and packet buffers, handles interrupts, drives NAPI receive polling, and implements basic transmit, MAC address, and multicast/promiscuous operations.

## Important APIs/data structures
The main callbacks are `moxart_mac_probe()`, `moxart_remove()`, `moxart_mac_open()`, `moxart_mac_stop()`, `moxart_mac_start_xmit()`, `moxart_rx_poll()`, `moxart_mac_interrupt()`, `moxart_mac_set_rx_mode()`, and `moxart_set_mac_address()`.

The central private object is `struct moxart_mac_priv_t` from `moxart_ether.h`. It stores the platform device, mapped register base, cached MAC/interrupt register values, NAPI object, netdev pointer, descriptor bases, DMA mappings, buffer arrays, ring indices, Tx skb pointers, and Tx spinlock.

The netdev callback table is `moxart_netdev_ops`, and the platform binding is `moxart_mac_driver` with OF compatible string `"moxa,moxart-mac"`.

## Control flow
Probe allocates an Ethernet netdev, parses and maps the IRQ, maps the MMIO resource, obtains the MAC address from firmware or generates a random address, initializes the Tx lock, allocates coherent descriptor rings and separate Tx/Rx packet buffers, requests the IRQ, adds NAPI, assigns netdev ops, and registers the netdev.

Open enables NAPI, resets the MAC, writes the MAC address registers, initializes descriptor rings, enables interrupt and DMA/MAC control bits, and starts the netdev queue. Stop disables NAPI and the netdev queue, masks interrupts, disables the MAC, and unmaps all Rx DMA mappings made during ring setup.

Receive interrupt handling masks receive interrupts and schedules NAPI. `moxart_rx_poll()` walks Rx descriptors until budget or DMA-owned descriptor, checks error bits, bounds frame length, syncs the DMA buffer for CPU access, allocates an skb, copies received data into it, submits it to GRO, updates statistics, returns descriptor ownership to DMA, and re-enables receive interrupts on completion.

Transmit is serialized by `txlock`. The driver checks descriptor availability, stops the queue near exhaustion, maps the skb data, records length and skb pointer, writes physical and virtual descriptor addresses, pads short frames, syncs for device access, sets first/last/end descriptor flags, transfers descriptor ownership to DMA, writes the Tx poll demand register, advances the head index, and updates the watchdog timestamp. Tx completion is handled from interrupt context by unmapping all descriptors from tail to head, updating stats, consuming SKBs, and waking the queue when enough space returns.

## Dependencies
The driver depends on register offsets, bit definitions, descriptor formats, ring sizes, and private state from `moxart_ether.h`. It uses platform driver APIs, OF address and IRQ helpers, netdev core APIs, NAPI, DMA mapping/coherent allocation, IRQ registration, CRC32 multicast hashing, circular-buffer helpers, and MMIO accessors.

## Integration points
The platform integration is the OF match table and `module_platform_driver()`. Netdev integration is through `moxart_netdev_ops`, NAPI, and `register_netdev()`. Hardware integration occurs through direct MMIO writes to MAC control, interrupt, descriptor-base, poll-demand, multicast hash, and address registers.

## Risks
The driver copies Rx packets out of fixed DMA buffers and maps Tx SKB data directly. Incorrect DMA sync/unmap lengths or descriptor ownership barriers can corrupt traffic. The Tx path maps only up to `TX_BUF_SIZE` bytes, so packets larger than the buffer are truncated before descriptor submission rather than segmented.

Multicast hash programming ORs bits into the hardware hash registers but does not clear previous hash state before rebuilding the list, which can leave stale multicast filters after address-list changes.

The interrupt handler does not explicitly acknowledge all interrupt status bits in this file. Correct behavior depends on hardware status semantics and mask updates. Probe failure cleanup must also handle partially allocated descriptor and buffer resources.

## Test/build signals
Build signals include successful compilation with `CONFIG_ARM_MOXART_ETHER` and the platform, OF, DMA, NAPI, and netdev APIs enabled.

Runtime signals include platform probe from a `moxa,moxart-mac` device tree node, IRQ request success, netdev registration, interface up/down, Tx completion interrupts, Rx NAPI delivery, queue stop/wake behavior under ring pressure, random MAC fallback, multicast/promiscuous mode changes, and clean remove after traffic.
