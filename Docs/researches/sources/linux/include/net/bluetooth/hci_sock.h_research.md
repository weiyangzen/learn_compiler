# Research: sources/linux/include/net/bluetooth/hci_sock.h

## Purpose

This header defines the user/kernel HCI socket ABI: socket options, control message flags, socket address, channels, packet filters, ioctl command numbers, and request/response structures for HCI device, connection, authentication, and inquiry operations.

## Important APIs/Data Structures

`struct sockaddr_hci` identifies the Bluetooth family, device index, and HCI channel. Channels include raw, user, monitor, control, and logging. `struct hci_filter` and `struct hci_ufilter` select packet types, events, and opcodes. Ioctl payloads include `hci_dev_stats`, `hci_dev_info`, `hci_conn_info`, `hci_dev_req`, variable-length device and connection list requests, `hci_auth_info_req`, and `hci_inquiry_req`.

## Control Flow

Users bind an HCI socket to a device/channel through `sockaddr_hci`, configure packet metadata with socket options such as data direction, filter, and timestamp, then receive matching HCI packets or issue ioctls. Ioctl commands drive device up/down/reset/stat reset, device and connection enumeration, raw/scan/auth/encrypt/link setting updates, address block/unblock, and inquiry.

## Dependencies

The header depends on Bluetooth address definitions, ioctl encoding macros, little-endian integer types, and flexible-array annotations. It is consumed by HCI socket implementation and user-facing Bluetooth tooling.

## Integration Points

`bluetooth.h` declares HCI socket init/cleanup and flag helpers. `hci_core.h` exposes HCI socket event fanout and device event delivery. Management/control sockets and monitor sockets share channel concepts with this ABI.

## Risks

This is an ABI surface: structure layout, ioctl numbers, and channel IDs must remain stable. Variable-length list requests require careful bounds checking. Filters use bit masks with fixed bit limits, so conversions between kernel and user filter layouts must preserve semantics. `HCI_DEV_NONE` must be handled distinctly from real device IDs.

## Test/Build Signals

Build signals include HCI socket support and UAPI compatibility builds. Runtime signals include binding to raw/user/monitor/control/logging channels, filter behavior, timestamp and direction control messages, ioctl enumeration, device state changes, and inquiry results.
