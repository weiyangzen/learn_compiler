# Research: sources/linux/drivers/net/usb/cdc_ether.c

## Purpose
This file provides the generic CDC Ethernet and MDLM/WWAN `usbnet` binding used by many USB Ethernet-like devices. It parses CDC descriptors, claims the paired data interface, obtains endpoints and MAC addresses, handles CDC link/speed notifications, updates packet filters, and contains a large device table with blacklists and WWAN/ZTE quirks.

## Important APIs/Data Structures
The central state is `struct cdc_state`, stored in `dev->data`, with control/data interfaces and parsed CDC descriptors. `usbnet_generic_cdc_bind()` is the generic descriptor/interface binder; `usbnet_ether_cdc_bind()` adds initial packet-filter programming; `usbnet_cdc_bind()` additionally reads the Ethernet MAC address. `usbnet_cdc_update_filter()` sends `USB_CDC_SET_ETHERNET_PACKET_FILTER` based on netdev flags. `cdc_info`, `zte_cdc_info`, and `wwan_info` are `driver_info` variants.

## Control Flow
`usbnet_generic_cdc_bind()` looks for CDC descriptors in interface, config, or endpoint extra data to handle nonconforming firmware. It parses descriptors with `cdc_parse_cdc_header()`, detects RNDIS-like interfaces when that support is enabled, locates control and data interfaces from the union descriptor, tolerates several RNDIS hard-wiring quirks, validates data-interface class, applies CDC header/ether/MDLM checks, claims the data interface if separate, obtains endpoints, and validates the optional interrupt status endpoint. It then overrides ethtool ops with CDC-specific link reporting.

`usbnet_cdc_status()` processes `USB_CDC_NOTIFY_NETWORK_CONNECTION` and `USB_CDC_NOTIFY_SPEED_CHANGE`, including split speed notifications. `usbnet_cdc_zte_status()` works around duplicate carrier-on notifications by forcing off then on. `usbnet_cdc_zte_rx_fixup()` rewrites bogus locally administered destination MACs to the real device address. Unbind releases the peer interface from either control or data disconnect paths.

## Dependencies
The file depends on `usbnet`, USB CDC descriptor parsing and notifications, Ethernet helpers, optional RNDIS/ActiveSync descriptor predicates, ethtool, and generic USB PM via `usbnet_suspend()`/`usbnet_resume()`.

## Integration Points
Several other drivers can use exported symbols from this file, including generic CDC bind/unbind/status/filter helpers and the ZTE RX fixup. The module itself registers `cdc_driver` using `usbnet_probe()` and a device table that first blacklists devices better handled by other drivers, then whitelists specific WWAN/ZTE devices, and finally matches generic CDC Ethernet or MDLM interfaces.

## Risks
Descriptor parsing is deliberately tolerant, but that tolerance creates risk of binding to devices better handled elsewhere; the blacklist ordering is therefore critical. Interface claiming must correctly clean up on every bind failure. RNDIS-like fallback logic can mask malformed descriptors. Packet filter control requests are optional and can fail on nonconforming devices. ZTE quirks intentionally alter carrier and MAC behavior only for matched devices.

## Test/Build Signals
Build signals include exported CDC helper symbols resolving and `cdc_driver` compiling with the large `products[]` table. Runtime signals include binding to a standards-compliant CDC ECM device, correct peer interface claiming/release, MAC address fetch, status endpoint carrier/speed updates, multicast/promiscuous filter requests, and non-binding of blacklisted Zaurus, Realtek, Aquantia, QMI, and other devices listed with `driver_info = 0`.
