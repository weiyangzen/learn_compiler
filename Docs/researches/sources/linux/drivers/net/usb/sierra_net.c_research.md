# Research: sources/linux/drivers/net/usb/sierra_net.c

## Purpose
USB-to-WWAN `usbnet` driver for Sierra Wireless Direct IP modems. It manages Sierra HIP control/data framing, modem sync/restart handshakes, link-sense indications, WWAN-style packet filtering, and Ethernet-header adaptation for IP payloads.

## Important APIs/Data Structures
- `struct sierra_net_data` stores link state, HIP transmit templates, sync/shutdown messages, interface number, work flags, work item, timer, and backpointer to `struct usbnet`.
- HIP parsing is represented by `struct hip_hdr` and `struct param`; helpers `parse_hip` and `build_hip` decode and create normal or extended HIP headers.
- Link-sense payloads are modeled by `struct lsi_umts`, `struct lsi_umts_single`, and `struct lsi_umts_dual`.
- Netdev operations reuse `usbnet` open, stop, xmit, timeout, MTU, stats, MAC, and address validation.
- `sierra_net_info_direct_ip` selects `FLAG_WWAN | FLAG_SEND_ZLP` plus bind, unbind, status, RX fixup, and TX fixup callbacks.

## Control Flow
- `sierra_net_probe` delegates bind/setup to `usbnet_probe`, starts the interrupt status URB with `usbnet_status_start`, then initiates the modem sync sequence through `sierra_net_dosync`.
- Bind verifies three endpoints, collects endpoints including a status endpoint, allocates private data, makes the MAC address unique using an atomic interface counter plus USB interface number, prepares HIP sync/shutdown/TX templates, sizes RX URBs, sets WWAN/no-ARP netdev behavior, initializes work and timer, and verifies firmware attributes for DHCP support.
- Status notifications ignore standard connection/speed messages and queue work on `USB_CDC_NOTIFY_RESPONSE_AVAILABLE`.
- `sierra_net_kevent` fetches encapsulated responses, parses HIP, handles UMTS link-sense indications, firmware restart indications, host/modem sync messages, and timer-expiry resync work.
- RX fixup parses one or more HIP-framed IP packets, validates the extended IP-in ID, strips the HIP header, fabricates Ethernet source/destination/protocol fields, clones intermediate packets, and leaves the final packet for `usbnet`.
- TX fixup only transmits while link is up and the SKB is linear Ethernet IPv4/IPv6. It prepends an extended HIP IP-out header, optionally appends one tail byte to avoid zero-length-packet issues, and drops unsupported or link-down packets.
- Unbind shuts down timer/work, sends a HIP shutdown message, stops status URBs, and frees private state.

## Dependencies
- `usbnet` for endpoint discovery, status URBs, bulk data flow, and MII/ethtool helpers.
- USB CDC encapsulated command/response notifications for modem control messages.
- IP/UDP/Ethernet headers and unaligned big-endian helpers for HIP and link-sense parsing.
- A Sierra vendor request `SWI_USB_REQUEST_GET_FW_ATTR` used to reject incompatible firmware.

## Integration Points
- Registered as USB driver `sierra_net`, matching Direct IP functions on interface numbers 7, 10, and 11 for Sierra and AT&T vendor/product pairs.
- Integrates with `usbnet` as a WWAN device rather than a normal LAN NIC; the netdev is no-ARP and link comes from modem LSI messages.
- The workqueue and timer bridge interrupt notifications to sleepable control transfers.
- The driver mutates Ethernet headers to map Direct IP modem payloads onto the Linux network stack's Ethernet-oriented `usbnet` path.

## Risks
- HIP length parsing and multi-packet SKB mutation are central trust boundaries for device-provided data.
- Link state gates all TX; if sync/restart or LSI handling stalls, packets are dropped and carrier errors increase.
- `sierra_net_tx_fixup` requires sufficient headroom and tailroom and does not expand SKBs, so upstream assumptions about headroom matter.
- Firmware compatibility depends on a vendor attribute bit; devices with different firmware behavior can fail bind.
- Timer/work teardown ordering is important because work can issue USB control transfers while unbind is trying to send shutdown and free private data.

## Test/Build Signals
- Build signal: compiles as USB driver `sierra_net` with no dynamic IDs.
- Probe signal: exactly three endpoints and a status endpoint must be detected, and firmware attribute query must return the DHCP-support bit.
- Runtime signal: sync/restart messages should stop the sync timer, LSI messages should toggle `usbnet_link_change`, and ethtool link should follow `link_up && netif_running`.
- Data-path signal: malformed HIP headers increment RX length/frame errors; link-down TX increments carrier errors and drops the SKB.
