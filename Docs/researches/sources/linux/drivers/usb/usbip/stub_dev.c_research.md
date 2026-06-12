# Research: sources/linux/drivers/usb/usbip/stub_dev.c

## Purpose
This file implements USB device binding and sysfs socket control for the USB/IP host driver. It claims selected physical USB devices and starts/stops per-device RX/TX kernel threads for remote access.

## Important APIs and Data Structures
It defines sysfs attributes `usbip_status` and `usbip_sockfd`, the `usbip_groups` attribute group, event callbacks for shutdown/reset/unusable transitions, `stub_device_alloc()`, `stub_probe()`, and `stub_disconnect()`. It uses `struct stub_device`, `struct bus_id_priv`, and the shared `struct usbip_device`.

## Control Flow
When a matched USB device probes, the driver allocates `stub_device`, checks the busid table, rejects hubs and devices on `vhci_hcd`, stores driver data, records the device in `bus_id_priv`, and claims the hub port. Writing a valid TCP sockfd to `usbip_sockfd` validates state and socket type, creates RX/TX threads, stores the socket and tasks, and marks the device used. Writing `-1` schedules a down event. Disconnect releases the hub port, stops the event handler unless already inside it, frees the stub device, and updates busid state.

## Dependencies
The file depends on USB device-driver APIs, hub port claim/release, socket fd lookup, kthreads, USB/IP event handling, and busid helpers from `stub_main.c`.

## Integration Points
It exports `struct usb_device_driver stub_driver` for `stub_main.c` registration. It launches `stub_rx_loop()` and `stub_tx_loop()`, uses `usbip_event_add()` for teardown/error flow, and exposes per-device sysfs controls consumed by USB/IP userspace.

## Risks
Socket handoff is race-sensitive because sysfs, event handler, RX/TX threads, and disconnect all touch shared state. Hub port claim/release must balance. Device reset can change USB devnum while the USB/IP `devid` stays fixed. The source snapshot contains a duplicated `busnum` declaration, which is a build risk if not intentional in this corpus.

## Test and Build Signals
Build signals include successful compilation of `stub_driver` and sysfs groups. Runtime signals include busid-selected devices binding to `usbip-host`, `usbip_status` transitions from available to used/error, RX/TX thread creation after socket write, clean shutdown on `-1`, and port release/rebind after disconnect.
