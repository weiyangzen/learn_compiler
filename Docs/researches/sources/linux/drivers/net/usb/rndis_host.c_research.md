# Research: sources/linux/drivers/net/usb/rndis_host.c

## Purpose
Host-side RNDIS support on top of `usbnet`. The file binds CDC-like RNDIS USB interfaces, performs the RNDIS control-message handshake, exposes Ethernet-style netdev operations, and translates packets between Linux Ethernet SKBs and RNDIS packet framing.

## Important APIs/Data Structures
- Exported helper APIs: `rndis_status`, `rndis_command`, `generic_rndis_bind`, `rndis_unbind`, `rndis_rx_fixup`, and `rndis_tx_fixup`.
- RNDIS message structs from `<linux/usb/rndis_host.h>` drive all control traffic: init, query, set, halt, reset, keepalive, indicate, and data headers.
- `struct cdc_state` is stored in `dev->data` by the CDC binder and supplies the control/data interfaces used by RNDIS control requests.
- `rndis_info`, `rndis_poll_status_info`, and `zte_rndis_info` are `usbnet` `driver_info` profiles that select normal, status-polled, or ZTE destination-MAC-fixup behavior.
- `rndis_netdev_ops` intentionally omits MTU change support while using normal `usbnet` open, stop, xmit, timeout, stats, MAC, and address validation operations.

## Control Flow
- USB matching reaches `usbnet_probe`, which uses one of this file's `driver_info` structures. `rndis_bind` calls `generic_rndis_bind` with a non-wireless physical-medium requirement; ZTE devices additionally randomize locally administered MAC addresses when needed.
- `generic_rndis_bind` first runs `usbnet_generic_cdc_bind`, sizes RNDIS header overhead and RX URBs, sends `RNDIS_MSG_INIT`, optionally calls an `early_init` hook, queries physical medium and permanent Ethernet address, then enables data transfer with `RNDIS_OID_GEN_CURRENT_PACKET_FILTER`.
- `rndis_command` sends a CDC encapsulated command, optionally polls the status endpoint for devices that require it, then polls `GET_ENCAPSULATED_RESPONSE` until the expected completion XID arrives. It handles asynchronous indicate and keepalive messages encountered while waiting.
- RX path `rndis_rx_fixup` validates RNDIS data headers, strips RNDIS framing, splits batched packets with `skb_clone`, optionally applies ZTE destination MAC repair, and returns the final SKB to `usbnet`.
- TX path `rndis_tx_fixup` ensures headroom, prepends a `struct rndis_data_hdr`, fills message/data length fields, and returns the framed SKB for bulk OUT.
- Unbind sends `RNDIS_MSG_HALT` best-effort, then releases the CDC interface pairing through `usbnet_cdc_unbind`.

## Dependencies
- Linux USB CDC and `usbnet` helpers: encapsulated control requests, `usbnet_generic_cdc_bind`, `usbnet_cdc_unbind`, `usbnet_probe`, `usbnet_disconnect`, suspend, and resume.
- RNDIS constants and wire structs from `<linux/usb/rndis_host.h>`.
- Ethernet helpers for MAC address setup, validation, and randomization.
- Optional ZTE fixup helper `usbnet_cdc_zte_rx_fixup` selected by `RNDIS_DRIVER_DATA_DST_MAC_FIXUP`.

## Integration Points
- Registered as USB driver `rndis_host` with class/interface matches for RNDIS, ActiveSync, wireless-controller tethering, ZTE variants, Hytera radios, and a Novatel modem interface.
- Other RNDIS-like drivers can reuse the exported bind, unbind, RX, TX, and command helpers.
- The file is a protocol bridge: control traffic uses CDC encapsulated commands while data traffic is ordinary `usbnet` bulk traffic with `FLAG_FRAMING_RN`.

## Risks
- RNDIS control sequencing is fragile because only one request is assumed pending; adding concurrent command users would require serialization or XID dispatch.
- `rndis_query` validates offsets and lengths inside a fixed 1 KiB control buffer; mistakes here could expose malformed-device parsing bugs.
- MTU and transfer-size negotiation adjusts MTU downward when devices report small max transfers, so callers must not assume requested MTU survives bind.
- Batched RX splitting relies on RNDIS length fields and SKB mutation; malformed lengths can drop the entire aggregate.
- ZTE-specific MAC fixup and poll-status behavior are controlled through `driver_info->data`, so new device IDs need accurate quirk selection.

## Test/Build Signals
- Build signal: this file depends on `CONFIG_USB_USBNET` infrastructure and compiles into the `rndis_host` USB driver with exported symbols.
- Probe signal: successful bind logs negotiated hard MTU, RX buffer length, and alignment after `RNDIS_MSG_INIT`.
- Runtime signal: link/media indications appear through `rndis_msg_indicate`; command failures log the RNDIS OID and errno.
- Data-path signal: RX frame errors increase on malformed RNDIS messages, while TX failures appear through `usbnet` bulk submission paths.
