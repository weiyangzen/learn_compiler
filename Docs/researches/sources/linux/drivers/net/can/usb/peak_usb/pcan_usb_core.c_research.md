# Research: sources/linux/drivers/net/can/usb/peak_usb/pcan_usb_core.c

## Purpose
Provides the common USB, netdevice, CAN, ethtool, sysfs, timestamp, probe, disconnect, open, close, TX, RX, and restart framework for PEAK-System USB CAN adapters. Device-specific files supply `struct peak_usb_adapter` callbacks while this core owns the shared lifecycle and SocketCAN integration.

## Important APIs/data structures
The module-level USB ID table maps PEAK vendor/product IDs to adapter descriptors such as `pcan_usb`, `pcan_usb_pro`, and FD-family variants. Key exported helpers are `pcan_dump_mem()`, `peak_usb_init_time_ref()`, `peak_usb_update_ts_now()`, `peak_usb_set_ts_now()`, `peak_usb_get_ts_time()`, `peak_usb_netif_rx_64()`, `peak_usb_async_complete()`, `peak_usb_restart_complete()`, `pcan_get_ts_info()`, `peak_usb_get_eeprom_len()`, `peak_usb_get_eeprom()`, and `peak_usb_set_eeprom()`.

The core uses `struct peak_usb_device` instances from `pcan_usb_core.h`, anchored RX/TX URB lists, `struct peak_tx_urb_context` echo slots, and sibling links to represent multi-channel USB interfaces.

## Control flow
`peak_usb_probe()` selects the adapter from `id->driver_info`, lets the backend validate the interface, then calls `peak_usb_create_dev()` once per controller. Device creation allocates a CAN netdev, initializes CAN timing and mode callbacks, sets endpoint addresses, registers sysfs and ethtool hooks, links siblings, registers the CAN device, invokes backend init, forces bus-off, and caches the CAN channel ID.

`peak_usb_ndo_open()` calls `open_candev()`, then `peak_usb_start()`. Start submits RX URBs, preallocates TX URBs and buffers, runs the backend start callback, marks the device started, turns the bus on, and sets CAN state active. RX completion verifies USB status, calls the backend decoder only while started, and resubmits the URB. TX validates skb data, finds a free echo context, asks the backend encoder to fill the transfer buffer, anchors and submits the URB, and applies queue backpressure at `PCAN_USB_MAX_TX_URBS`. TX completion releases echo skb state, updates statistics, and wakes the queue. Stop clears started state, stops the queue, closes the CAN device, kills URBs, runs backend stop, and turns the bus off.

## Dependencies
It depends on Linux USB core registration, bulk URBs and anchors, netdevice and ethtool APIs, SocketCAN device helpers, sysfs attribute groups, kernel timekeeping, and backend descriptor definitions from `pcan_usb_core.h`.

## Integration points
Backend files integrate by filling `struct peak_usb_adapter` with endpoint sizes, clock and bit timing constants, controller count, ethtool ops, and callbacks for init/free/open/start/stop/bus control, encoding, decoding, restart, channel ID, and error counters. Userspace sees registered CAN netdevices, the `peak_usb/can_channel_id` sysfs attribute, ethtool timestamp and EEPROM operations, and standard CAN rtnetlink mode/bitrate controls.

## Risks
The core assumes backend callbacks obey buffer sizes and endpoint choices declared in the descriptor. Multi-channel sibling management is order-dependent during create and disconnect. RX callbacks resubmit URBs from atomic context, so allocation and backend decoding must not sleep unexpectedly. Restart is invoked from CAN timer context and must use asynchronous backend operations. EEPROM writes combine byte ranges with a freshly read channel ID, so backend get/set operations must be consistent about endianness and valid ranges.

## Test/build signals
Build signals include successful compilation of the `peak_usb` module and linkage of all extern adapter descriptors. Runtime signals include USB probe/attach logs, per-channel `attached to ...` messages, sysfs `peak_usb/can_channel_id`, ethtool EEPROM reads/writes, hardware timestamp configuration accepting only RX all, TX/RX packet stats, warnings for URB submission or resubmission failures, and clean module unload logs after backend `dev_exit()` calls.
