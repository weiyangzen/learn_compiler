# Research: sources/linux/drivers/net/usb/ipheth.c

## Purpose

`ipheth.c` implements Apple iPhone USB Ethernet tethering support. It creates an Ethernet netdev for Apple vendor-specific tethering interfaces, obtains the phone MAC address by control request, optionally enables a limited NCM receive mode, and moves Ethernet frames over one bulk IN and one bulk OUT endpoint.

## Important APIs/data structures

- `struct ipheth_device` is the per-netdev private state. It stores the USB device/interface, netdev, TX/RX URBs and coherent buffers, control buffer, endpoint addresses, carrier polling work, pairing state, RX parser callback, and RX buffer length.
- `ipheth_rcvbulk_callback_legacy` handles legacy RX by skipping a two-byte alignment prefix and passing one Ethernet frame to `ipheth_consume_skb`.
- `ipheth_rcvbulk_callback_ncm` parses the iOS-specific subset of CDC NCM RX framing: fixed NTH16, fixed-size NDP16 table, and up to 21 datagrams plus a null entry.
- `ipheth_carrier_set` sends the carrier-check control request and updates carrier/queue state.
- `ipheth_get_macaddr` and `ipheth_enable_ncm` are Apple-specific control request helpers.
- `ipheth_netdev_ops` provides open, stop, start_xmit, and tx_timeout.

## Control flow

Probe allocates an Ethernet netdev, finds alternate setting `IPHETH_ALT_INTFNUM` for interface number 2, locates bulk IN/OUT endpoints, allocates a control buffer, reads the MAC address, and tries to enable NCM mode. If NCM enable succeeds, RX buffer size grows to 65536 and the RX callback switches to the NCM parser; otherwise the legacy parser remains active. It allocates coherent TX/RX buffers and URBs, registers the netdev, and starts with carrier off and TX queues stopped.

Opening the netdev selects alternate interface 1, performs an initial carrier check, submits the RX URB, and schedules periodic carrier polling. Closing stops the queue and cancels carrier work, but does not free URBs.

RX completion ignores normal shutdown statuses, empty URBs, and a documented four-byte control frame. Other payloads are parsed by the selected legacy or NCM callback, then the driver marks pairing as confirmed and resubmits the RX URB. Legacy RX strips the leading alignment bytes. NCM RX validates signatures and datagram bounds, injects each datagram as a separate SKB, and treats the null datagram pointer entry as successful end of packet table.

TX copies the SKB into the coherent TX buffer, submits a bulk OUT URB, stops the queue until completion, and updates TX stats. Completion wakes the queue on success; on errors it schedules immediate carrier polling. TX timeout unlinks the TX URB.

Disconnect unregisters the netdev, kills URBs, frees coherent buffers/control buffer, and frees the netdev.

## Dependencies

The driver depends on USB core, netdevice/Ethernet helpers, coherent USB DMA buffers, delayed work, and CDC NCM structure definitions for receive parsing. It is not a `usbnet` mini-driver; it manages URBs and netdev stats directly.

## Integration points

- Matches Apple vendor `0x05ac` with interface class `255`, subclass `253`, protocol `1`.
- Sends Apple-specific control commands for MAC address, NCM enable, and carrier check.
- Registers a regular Ethernet netdev named initially as `eth%d`.
- Uses alternate interface setting 1 for the tethering data path.
- Periodically polls link state with delayed work because carrier state comes from a control request.

## Risks

- The source comment notes the phone must be paired; unpaired devices may bind but never respond usefully. Carrier checks are skipped until the driver has received traffic and set `confirmed_pairing`.
- NCM parsing intentionally supports only iOS tethering RX behavior, not full CDC NCM. Changes in iOS framing or descriptor behavior can break receive.
- `ipheth_close` cancels work but does not kill the RX URB; URB lifetime depends on close/disconnect ordering and callback status handling.
- TX uses a single coherent buffer and stops the queue for each submitted URB, so throughput and latency are sensitive to completion behavior.
- Control-frame filtering is based on a known four-byte pattern with undocumented semantics.

## Test/build signals

- Compile coverage should include USB, Ethernet netdev, delayed work, and CDC NCM header structures.
- Probe validation should cover endpoint discovery on alternate setting 1, MAC control request success/short-packet failure, NCM-enable success and fallback.
- Runtime tests should include paired and unpaired device behavior, carrier polling, legacy RX, NCM RX with multiple datagrams and invalid bounds, TX timeout recovery, disconnect while open, and repeated open/close cycles.
