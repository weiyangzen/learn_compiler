# Research: sources/linux/drivers/net/ethernet/ezchip/nps_enet.c

## Purpose
`nps_enet.c` is the EZchip NPS management Ethernet platform driver. It implements a simple non-DMA MAC where frames are copied through memory-mapped TX/RX FIFOs, with one in-flight TX skb and NAPI handling for RX and TX completion.

## Important APIs/Data Structures
- `nps_netdev_ops` implements open, stop, start_xmit, set MAC address, RX mode, and optional netpoll controller.
- `struct nps_enet_priv` stores the register base, IRQ, current TX skb, NAPI object, and cached MAC configuration registers.
- `nps_enet_rx_handler()` reads RX control status, validates frame length/errors, allocates an skb, copies from the RX FIFO, and acknowledges RX.
- `nps_enet_tx_handler()` handles one pending TX completion, updates stats, frees the skb, and wakes the queue.
- `nps_enet_hw_reset()`, `nps_enet_hw_enable_control()`, and `nps_enet_hw_disable_control()` program hardware reset, MAC configuration, interrupts, flow control, and filtering.

## Control Flow
Probe requires a device tree node, allocates a netdev, maps registers, obtains a MAC address or random fallback, gets the IRQ, adds weighted NAPI, and registers the netdev. Open resets private state, disables hardware, requests the IRQ, enables NAPI, resets/enables hardware, and starts the queue. TX stops the queue, stores the skb, uses a write memory barrier, writes frame words to the TX FIFO, and kicks hardware. IRQ checks TX pending and RX-ready bits, masks buffer interrupts, and schedules NAPI. NAPI handles TX completion first, then one RX frame, completes polling, re-enables interrupts, and reschedules if a TX completion raced with interrupt enabling. Stop disables NAPI, stops the queue, disables hardware, and frees the IRQ.

## Dependencies
- Device tree resources: compatible `ezchip,nps-mgt-enet`, MMIO resource, MAC address, and IRQ.
- Register definitions and endian MMIO helpers from `nps_enet.h`.
- Linux netdev, NAPI, platform driver, interrupt, skb, and OF networking helpers.

## Integration Points
- Built by `ezchip/Makefile` under `CONFIG_EZCHIP_NPS_MANAGEMENT_ENET`.
- Kconfig help states the device is intended for debug or management use and lacks DMA.
- Promiscuous mode toggles destination-address and multicast discard bits in cached MAC config.

## Risks
- Only one frame can be in flight; TX queue handling depends on the TX completion interrupt or NAPI reschedule race check.
- The NAPI poll weight is two and RX handler processes at most one frame per poll invocation.
- FIFO copy paths handle unaligned buffers manually; endian assumptions are important.
- Multicast support is explicitly disabled in probe.
- `nps_enet_set_mac_address()` rejects changes while running.

## Test/Build Signals
- Probe should log the shared RX/TX IRQ after successful registration.
- Runtime checks include simple ping/ARP traffic, forced TX completion, RX error and CRC counters, promiscuous mode toggling, random-MAC fallback, and netpoll if configured.
- Build requires `OF_IRQ` and `HAS_IOMEM` through Kconfig.
