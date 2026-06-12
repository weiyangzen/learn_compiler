# Research: sources/linux/drivers/usb/gadget/function/f_ncm.c

## Purpose

`f_ncm.c` implements a USB CDC Network Control Model gadget function. It exposes a CDC control interface, a data interface with inactive and active alternate settings, and a network link backed by `u_ether`. The driver packages Ethernet frames into NCM NTBs for USB IN traffic, unwraps incoming NTBs into Ethernet skbs, handles CDC/NCM control requests, and sends network connection/speed notifications.

## Important APIs/Data Structures

- `struct f_ncm` embeds `struct gether port` and adds control/data interface ids, CDC MAC string, notification endpoint/request state, NCM parser settings, CRC mode, notification lock, netdev pointer, transmit aggregation skbs, datagram count, and an hrtimer flush timer.
- `struct ndp_parser_opts` abstracts the differences between NCM16 and NCM32: signatures, NTH/NDP/DPE sizes, alignment, and field widths.
- `ndp16_opts` and `ndp32_opts` select the active parser and writer behavior; `ncm->ndp_sign` is updated to include the CRC signature bit when CRC mode is enabled.
- `ntb_parameters` advertises supported NTB formats, max IN/OUT NTB sizes, payload alignment, and divisor/remainder values.
- Descriptor tables define the IAD, CDC control descriptors, Ethernet descriptor, NCM descriptor, notification endpoint, inactive data interface, active data interface, and speed-specific bulk endpoints.
- USB function callbacks are `ncm_bind`, `ncm_unbind`, `ncm_set_alt`, `ncm_get_alt`, `ncm_setup`, `ncm_disable`, and `ncm_free`.
- `gether` integration points are `ncm_wrap_ntb`, `ncm_unwrap_ntb`, `ncm_open`, and `ncm_close`.

## Control Flow

Allocation in `ncm_alloc_inst` creates an Ethernet function instance with a default net device, configfs ethernet attributes, OS descriptor support, and default `max_segment_size = ETH_FRAME_LEN`. `ncm_alloc` creates the runtime function, exports the host MAC address string, initializes locks and NCM defaults, attaches `gether` state, and installs wrap/unwrap callbacks.

`ncm_bind` verifies ECM capability, registers or attaches the netdev for the gadget, attaches USB strings, allocates control and data interface ids, autoconfigures bulk IN/OUT and interrupt notification endpoints, allocates the notification request, mirrors endpoint addresses to HS/SS descriptors, assigns descriptors, configures open/close callbacks, initializes the TX hrtimer, and optionally installs OS descriptor table entries.

Control requests in `ncm_setup` handle Ethernet packet filter, NTB parameter readout, NTB input size get/set, NTB format get/set, and CRC mode get/set. Invalid requests fall through to a stall. `SET_NTB_INPUT_SIZE` completes through `ncm_ep0out_complete`, which validates the requested size before changing `port.fixed_in_len`.

Alternate setting flow is central. The control interface accepts only alt 0 and enables the notification endpoint. The data interface accepts alt 0 or 1; switching resets any existing network connection and NCM defaults. Alt 1 configures bulk endpoints, sets ZLP capability, resets the packet filter, calls `gether_connect`, and queues connection/speed notifications. `ncm_get_alt` reports active data altsetting from the IN endpoint enabled state.

TX wrapping in `ncm_wrap_ntb` optionally appends CRC, aggregates Ethernet skbs into an NTB up to the configured input size or DPE count, builds NTH and NDP metadata, and flushes partial NTBs either when full or when `ncm_tx_timeout` calls the netdev transmit path with a NULL skb. `package_for_tx` finalizes block length, NDP index, NDP length, padding, and terminating zero datagram entry.

RX unwrapping in `ncm_unwrap_ntb` validates NTH signature/header size/block length, follows one or more NDPs, validates datagram indexes and lengths, optionally verifies CRC, allocates fresh Ethernet skbs with correct truesize, queues them to the output list, and supports multiple NTBs in one USB skb plus Windows-style one-byte ZLP avoidance padding.

Notifications are serialized by `ncm->lock` and `notify_count`. `ncm_notify` schedules a speed-change notification followed by a connect notification; completion decrements the in-flight count and sends the next notification if needed.

## Dependencies

The file depends on USB CDC/gadget APIs, Linux netdevice/skbuff/etherdevice APIs, CRC32, hrtimer, configfs helpers, `u_ether.h`, `u_ether_configfs.h`, `u_ncm.h`, and `configfs.h`. It uses cleanup annotations for scoped allocation cleanup in bind.

## Integration Points

- USB composite registration is via `DECLARE_USB_FUNCTION_INIT(ncm, ncm_alloc_inst, ncm_alloc)`.
- `u_ether` supplies netdev setup, gadget attachment, connect/disconnect, bitrate reporting, MAC address handling, and transmit/receive integration.
- Configfs exposes Ethernet common attributes through macros for `dev_addr`, `host_addr`, `qmult`, `ifname`, plus NCM-specific `max_segment_size`.
- Microsoft OS descriptor integration is prepared when the composite device uses OS strings.
- Host protocol integration is CDC NCM, including class-specific requests, notification endpoint, inactive/active data altsettings, NCM16/NCM32 NTB formats, optional CRC mode, and Ethernet packet filter.

## Risks

- NTB parsing is security-sensitive: indexes, lengths, alignment, block sizes, CRCs, and chained NDPs are all host-controlled and must remain bounds-checked.
- TX aggregation maintains two skbs and an hrtimer. Error paths must free both partial skbs and reset state to avoid leaks or stale packet metadata.
- `ncm_tx_timeout` intentionally calls the netdev transmit operation with a NULL skb as an internal flush signal; this is unusual and noted in the source as a design wart.
- Control-request changes to NTB format or CRC mode immediately alter parser signatures. In-flight traffic across mode changes can fail parsing.
- Notification state is shared by completion callbacks and open/close/set-alt paths; lock and atomic semantics are required to avoid duplicate or lost notifications.
- `max_segment_size` is capped at `MAX_DATAGRAM_SIZE` for aggregation efficiency; changing this limit affects advertised Ethernet segment size and RX validation.
- Bind/unbind share a netdev across function instances through `bind_count`; incorrect reference handling can prematurely detach or leak the gadget netdev.

## Test/Build Signals

- Build signals: successful compile with `u_ether`, `u_ncm`, CDC descriptor definitions, cleanup helpers, and configfs ethernet macros.
- Enumeration signals: host should see an IAD, CDC NCM control interface, interrupt notification endpoint, data interface alt 0 with no endpoints, and data interface alt 1 with bulk IN/OUT endpoints.
- Control-path signals: host should successfully read NTB parameters, get/set NTB input size within bounds, switch between NCM16 and NCM32, switch CRC mode, and set Ethernet packet filter.
- Link signals: activating data altsetting 1 should connect the gether port and send speed/connect notifications; altsetting 0 or disable should disconnect.
- Data-path signals: Ethernet frames should aggregate into valid NTBs on TX and incoming NTBs should unwrap into one or more queued skbs, including CRC-enabled and multi-NTB cases.
- Error-path signals: malformed signatures, bad block lengths, bad datagram lengths, invalid indexes, or bad CRCs should purge output and drop the USB skb without leaking queued frames.
