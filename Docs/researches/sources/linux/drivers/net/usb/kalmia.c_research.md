# Research: sources/linux/drivers/net/usb/kalmia.c

## Purpose

`kalmia.c` is a `usbnet` mini-driver for Samsung Kalmia-based LTE USB modems such as GT-B3730 and GT-B3710. It binds the vendor-specific Ethernet data interface, sends two proprietary initialization packets to retrieve the modem MAC address, and translates Ethernet frames to and from the modem's proprietary framing.

## Important APIs/data structures

- `KALMIA_HEADER_LENGTH` is the six-byte proprietary frame header.
- `kalmia_send_init_packet` sends one initialization message on bulk OUT endpoint `0x02` and reads a fixed-size response from bulk IN endpoint `0x81`.
- `kalmia_init_and_get_ethernet_addr` sends two known init messages and copies the Ethernet address from the second response at offset 10.
- `kalmia_bind` validates that the interface is vendor-specific, verifies bulk endpoints, sets `usbnet` pipes and MTU-related fields, initializes the modem, and assigns the hardware address.
- `kalmia_tx_fixup` prepends the proprietary header and pads to four-byte alignment.
- `kalmia_rx_fixup` removes proprietary headers, handles multiple packets inside one USB transfer, and returns or manually injects resulting SKBs through `usbnet_skb_return`.

## Control flow

`usbnet_probe` binds the driver using `kalmia_info` for the switched modem product ID. `kalmia_bind` rejects non-vendor-specific interfaces so the AT command interface remains handled by another driver. It requires fixed bulk endpoints, sets `dev->in`, `dev->out`, disables status handling, increases `hard_header_len` for the private header, sets `hard_mtu` to 1400, and sets a larger RX URB size. The bind path then sends the two proprietary init packets and sets the netdev MAC address from the response.

TX fixup ensures there is room for a six-byte header and up to four bytes of alignment padding. It pushes a header starting with `0x57 0x44`, stores the Ethernet payload length as little-endian at bytes 2-3, copies EtherType bytes into header bytes 4-5, and pads the full frame to a four-byte boundary.

RX fixup iterates while the SKB has data. It expects data headers starting `0x57 0x44`, while two other known headers are logged as expected unknown frames. It pulls the six-byte header, calculates USB and Ethernet packet lengths, determines whether this is the last packet by checking for an end marker `0x57 0x5a ...`, trims a clone or the original SKB to one Ethernet packet, returns intermediate cloned packets via `usbnet_skb_return`, and leaves the final packet for `usbnet` by returning 1.

## Dependencies

The driver depends on `usbnet`, USB bulk messages, Ethernet helpers, unaligned little-endian accessors, SKB cloning/trimming, and a companion userspace mode-switch/control flow described in source comments. The actual modem control path is outside this file and expected to be handled by a CDC ACM/option-style serial driver.

## Integration points

- USB IDs include an unswitched Samsung ID for module autoloading and a switched modem ID that carries `kalmia_info`.
- Registers USB driver `kalmia` using generic `usbnet` probe, disconnect, suspend, and resume.
- Uses fixed endpoint addresses `0x81` and `0x02`.
- Exposes a WWAN network device through `usbnet` with `FLAG_WWAN`.
- Integrates with user space through required mode switching, AT commands on a separate modem port, and DHCP on the resulting network interface.

## Risks

- Initialization depends on hard-coded proprietary messages and fixed response lengths; firmware variants may fail or return unexpected MAC offsets.
- RX parsing handles undocumented frames and small packets with missing end markers, so malformed framing can cause drops or incorrect packet splitting.
- `kalmia_rx_fixup` may clone SKBs for multi-packet URBs under `GFP_ATOMIC`; memory pressure can drop entire transfers.
- TX header construction reads EtherType bytes after pushing the private header, relying on Ethernet layout and sufficient packet length.
- Fixed endpoint addresses and vendor-specific interface checks limit compatibility with descriptor variants.

## Test/build signals

- Compile tests should cover `usbnet`, unaligned accessors, SKB clone/trim paths, and USB bulk-message APIs.
- Probe tests need both unswitched and switched IDs: the unswitched ID should not successfully create a data netdev without matching `driver_info`, while the switched ID should bind and initialize.
- Runtime tests should check init packet exchange, MAC extraction, TX header and four-byte padding, RX single-packet and multi-packet splitting, expected-unknown frame handling, DHCP traffic, and inherited `usbnet` suspend/resume.
