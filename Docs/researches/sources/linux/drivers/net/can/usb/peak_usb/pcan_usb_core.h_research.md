# Research: sources/linux/drivers/net/can/usb/peak_usb/pcan_usb_core.h

## Purpose
Defines the shared PEAK USB CAN driver contract used by the common core and all PEAK adapter backends. It centralizes product IDs, queue sizing, command limits, adapter callback shape, common per-device state, timestamp state, TX context state, and helper prototypes.

## Important APIs/data structures
`struct peak_usb_adapter` is the main backend contract: it names the adapter, product ID, supported control modes, clocks, bit timing constants, controller count, ethtool operations, endpoint numbers, timestamp scaling, buffer sizes, private allocation size, and all device-specific callbacks. `struct peak_usb_device` embeds `struct can_priv` first, then tracks adapter pointer, controller index, USB device, netdev, URB anchors, TX echo contexts, command buffer, channel ID, hardware revision, endpoint addresses, and sibling links.

`struct peak_time_ref` stores host/device timestamp synchronization fields and adapter scaling parameters. `struct peak_tx_urb_context` binds a TX URB to a device and echo index. The header declares extern descriptors for classic, Pro, FD, Chip, Pro FD, and X6 adapters.

## Control flow
The header itself has no runtime control flow, but it defines how flow crosses file boundaries. The common core allocates `sizeof_dev_private`, initializes `peak_usb_device`, and invokes callbacks in `peak_usb_adapter`. Backends use the embedded base object to recover private containers, fill command buffers, decode RX URBs, encode TX messages, and share timestamp conversion helpers.

## Dependencies
It depends on SocketCAN types such as `struct can_priv`, `struct can_clock`, `struct can_bittiming_const`, `struct can_bittiming`, and `struct can_berr_counter`, USB types such as `struct usb_interface` and `struct urb`, netdevice and ethtool types, and kernel `ktime_t`.

## Integration points
This header is included by `pcan_usb_core.c`, `pcan_usb.c`, `pcan_usb_pro.c`, and `pcan_usb_fd.c`. Product IDs in the header feed the core USB ID table. Callback members provide the integration seam for netdev open/stop, CAN bit timing, CAN FD data bit timing, bus control, hardware timestamping, asynchronous restart, EEPROM/channel-ID operations, and backend-private cleanup.

## Risks
The ABI is internal to the module but tightly coupled: changing structure layout, callback semantics, endpoint array bounds, or max URB counts affects every backend. `PCAN_USB_MAX_CHANNEL` is two even though some descriptors represent product families, so backend code must not index beyond declared arrays. Timestamp fields rely on each adapter descriptor supplying correct `ts_used_bits`, scale, and shift values.

## Test/build signals
Build signals are compiler coverage across all PEAK backend files and failure if any extern adapter descriptor or callback signature diverges. Runtime validation is indirect: correct netdev creation, RX/TX operation, timestamp conversion, EEPROM access, and restart behavior show that the descriptor contract is being honored.
