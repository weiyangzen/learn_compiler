# Research: sources/linux/drivers/net/usb/cdc_eem.c

## Purpose
This file implements USB CDC Ethernet Emulation Model (EEM) support as a `usbnet` mini-driver. EEM carries Ethernet frames over a simpler USB model than CDC ECM by using two-byte EEM headers, optional link commands, optional bundling, and Ethernet FCS fields in the USB payload.

## Important APIs/Data Structures
The file has no private state structure. It relies on `usbnet` state and installs `eem_info` with `FLAG_ETHER | FLAG_POINTTOPOINT`, `eem_bind()`, `eem_rx_fixup()`, and `eem_tx_fixup()`. `EEM_HEAD` is the two-byte EEM header size. `eem_linkcmd()` and `eem_linkcmd_complete()` allocate and submit standalone bulk URBs for EEM link command replies, mainly echo responses.

## Control Flow
Probe is delegated to `usbnet_probe()` through `eem_driver`, matching interfaces with class `USB_CLASS_COMM`, subclass `USB_CDC_SUBCLASS_EEM`, and protocol `USB_CDC_PROTO_EEM`. `eem_bind()` collects endpoints with `usbnet_get_endpoints()` and increases hard header length/hard MTU to cover the EEM header, Ethernet FCS, and VLAN headroom.

TX through `eem_tx_fixup()` ensures enough headroom and tailroom, calculates and appends Ethernet CRC32, prepends an EEM data header with the CRC-valid bit set, and appends a zero-length EEM packet when the transfer would otherwise land exactly on the USB maxpacket boundary. RX through `eem_rx_fixup()` loops over a USB transfer containing one or more EEM payloads. Command packets are interpreted by command code: echo requests are cloned and replied to, suspend hints call `usbnet_device_suggests_idle()`, response hints are ignored, and unexpected commands are warned. Data packets validate length and FCS, split non-final frames to new skbs with `usbnet_skb_return()`, and return the final frame in-place when possible.

## Dependencies
The file depends on `usbnet`, USB core, CDC constants, skb headroom/tailroom helpers, CRC32, unaligned endian helpers, Ethernet/VLAN constants, and runtime PM hinting through `usbnet_device_suggests_idle()`.

## Integration Points
The main integration point is the `driver_info` passed through the USB ID table to `usbnet_probe()`. USB disconnect, suspend, and resume use generic `usbnet` callbacks. RX and TX integration happens entirely through `usbnet` fixup hooks.

## Risks
The RX parser must walk a possibly bundled transfer while preserving the final skb contract expected by `usbnet`; consuming only commands or zero-length packets can look like an RX error to the framework, as noted in the source comment. CRC handling must distinguish calculated CRC from the EEM `0xdeadbeef` sentinel mode. TX maxpacket padding uses an extra zero-length EEM packet because generic USB padding would be semantically invalid for EEM.

## Test/Build Signals
Build signals include successful compilation with `linux/usb/cdc.h`, `usbnet`, and CRC helpers. Runtime signals include probe of an EEM-class interface, normal Ethernet traffic, RX bundles containing multiple data frames, echo request/response behavior, suspend-hint idle suggestions, CRC error accounting, and packet lengths that exactly hit USB maxpacket boundaries.
