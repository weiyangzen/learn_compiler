# Research: sources/linux/drivers/net/usb/cdc-phonet.c

## Purpose
This file implements a USB CDC Phonet host network driver for Nokia devices exposing a vendor-specific CDC communication interface with Phonet descriptors. It presents a `usbpn%d` Phonet netdev using the kernel Phonet link-layer model rather than Ethernet.

## Important APIs/Data Structures
`struct usbpn_dev` is allocated as netdev private data with a flexible array of RX URB pointers. It tracks the netdev, control/data interfaces, USB device, bulk pipes, active data altsetting, disconnect state, TX queue depth, spinlocks, an in-progress fragmented RX skb, and a fixed pool of RX URBs. The Phonet netdev is configured by `usbpn_setup()` with `ARPHRD_PHONET`, `IFF_POINTOPOINT`, `IFF_NOARP`, one-byte hard headers, Phonet MTU limits, `phonet_header_ops`, and a small TX queue.

## Control Flow
`usbpn_probe()` parses CDC descriptors from the communication interface using `cdc_parse_cdc_header()`, requiring both a union descriptor and the Phonet magic marker. It locates the data interface, requires exactly two altsettings where one is inactive and one has two endpoints, determines RX/TX bulk pipes, claims the data interface, forces inactive mode until the netdev is opened, and registers the netdev.

Opening the netdev sets the data interface to the active altsetting and submits `rxq_size` RX URBs, each backed by a page. TX is handled by `usbpn_xmit()`, which accepts only `ETH_P_PHONET` skb protocols, submits a bulk URB with `URB_ZERO_PACKET`, increments `tx_queue`, and stops the queue if it reaches `dev->tx_queue_len`. `tx_complete()` updates stats, decrements queue depth, wakes the queue, frees the skb and URB. `rx_complete()` collects page fragments into `pnd->rx_skb` until a short page marks the last fragment, then sets Phonet protocol metadata, pulls the one-byte media header, updates stats, and submits to `netif_rx()`. Closing kills and frees all RX URBs and switches the data altsetting inactive.

## Dependencies
The file depends on USB CDC descriptor parsing, USB bulk URBs, page-fragment skb APIs, netdevice operations, Phonet headers and ioctls, spinlocks, and USB interface claiming/releasing.

## Integration Points
The USB device table matches Nokia vendor communication interfaces with subclass `0xFE`. The driver owns both control and data interfaces through `usb_driver_claim_interface()`. Network integration is via `usbpn_ops`; private ioctl `SIOCPNGAUTOCONF` reports `PN_DEV_PC`. Disconnect releases the peer interface and unregisters the netdev.

## Risks
RX reassembly is sensitive to page-sized URB boundaries and `MAX_SKB_FRAGS`; oversized fragmented messages drop the current skb and update length errors. Disconnect races are mitigated by the `disconnected` flag and URB killing in close, but TX URBs allocate per packet and complete asynchronously. Probe assumes a strict two-altsetting data interface shape. Any deviation in descriptors or endpoint ordering causes probe failure.

## Test/Build Signals
Build signals include `CONFIG_PHONET`-related headers resolving and `module_usb_driver(usbpn_driver)` compiling. Runtime signals include successful descriptor parsing, interface claim/release, open/close altsetting changes, Phonet packet TX only for `ETH_P_PHONET`, fragmented RX across multiple page URBs, queue stop/wake behavior, `SIOCPNGAUTOCONF`, and clean disconnect from either claimed interface.
