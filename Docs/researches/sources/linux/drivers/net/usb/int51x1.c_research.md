# Research: sources/linux/drivers/net/usb/int51x1.c

## Purpose

`int51x1.c` is a small `usbnet` mini-driver for Intellon INT51X1 USB powerline communication adapters. It adapts Ethernet frames to the device's two-byte length-header format and configures `usbnet` endpoints and Ethernet address handling.

## Important APIs/data structures

- `INT51X1_HEADER_SIZE` is the two-byte little-endian framing header added to TX packets and interpreted on RX.
- `int51x1_rx_fixup` validates minimal frame size, reads the device length field from the received buffer, trims the SKB, and returns it to `usbnet`.
- `int51x1_tx_fixup` adds the length header, pads packets to avoid device/USB zero-length-packet ambiguity, and ensures required headroom/tailroom.
- `int51x1_netdev_ops` mostly maps netdev operations to standard `usbnet` and Ethernet helpers.
- `int51x1_bind` reads the Ethernet address using `usbnet_get_ethernet_addr(dev, 3)`, adjusts hard header length/hard MTU for the private header, assigns netdev operations, and gets endpoints.

## Control flow

The USB driver is a standard `usbnet` wrapper. `usbnet_probe` selects `int51x1_info` from the ID table, calls `int51x1_bind`, and then uses the provided RX/TX fixups for data traffic.

TX fixup calculates the frame length plus private header. If the packet would be shorter than the USB max packet size, it adds enough tail padding to reach max packet size plus one byte. If the packet plus header is an exact multiple of the max packet size, it adds one pad byte so `usbnet` does not add an implicit zero-length packet that the device length accounting would not expect. It then pushes a two-byte little-endian length, masked to 11 bits, and zero-pads the tail if needed.

RX fixup requires at least two bytes, reads a little-endian length from the last two bytes of the SKB, trims the SKB to that length, and lets `usbnet` pass it up as Ethernet data.

## Dependencies

The file depends on `usbnet`, Ethernet helpers, SKB head/tailroom manipulation, and MII/ethtool headers included for `usbnet` conventions. Endpoint numbers are fixed in `driver_info` as IN endpoint 1 and OUT endpoint 2.

## Integration points

- Matches USB vendor/product `0x09e1:0x5121`.
- Registers USB driver `int51x1` with generic `usbnet_probe`, `usbnet_disconnect`, `usbnet_suspend`, and `usbnet_resume`.
- Uses `usbnet_cdc_update_filter` as `set_rx_mode`.
- Presents a normal Ethernet interface using `FLAG_ETHER`.

## Risks

- `int51x1_rx_fixup` reads the length from `skb->data[skb->len - 2]`; the initial `pskb_may_pull` only checks for a two-byte-accessible SKB, so corrupted short or inconsistent length fields can produce aggressive trimming.
- TX padding logic is tightly coupled to USB max-packet behavior and the device's own length interpretation.
- The 11-bit mask on `pack_len` may be device-required, but it silently wraps lengths beyond that mask if higher layers ever allow unexpected sizes.

## Test/build signals

- Compile validates only a small set of `usbnet`, Ethernet, and SKB APIs.
- Runtime tests should confirm MAC address retrieval from index 3, successful endpoint discovery, TX length-header/padding behavior for packets below maxpacket and exactly maxpacket-aligned packets, and RX trimming using captured device frames.
- Suspend/resume behavior is inherited from `usbnet` and should be smoke-tested with active traffic.
