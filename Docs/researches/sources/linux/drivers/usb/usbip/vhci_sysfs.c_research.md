# Research: sources/linux/drivers/usb/usbip/vhci_sysfs.c

## Purpose
This file implements the sysfs control plane for USB/IP VHCI. It exposes virtual-port status, total port count, attach, and detach controls used by USB/IP userspace to connect remote devices to virtual root-hub ports.

## Important APIs and Data Structures
The file defines `nports`, `attach`, `detach`, and dynamically named `status` attributes. `struct status_attr` stores per-controller status attribute names. Helpers validate ports, map status attribute names to controller IDs, format per-port state, and initialize/finish `vhci_attr_group`.

## Control Flow
`status_show()` prints a header and status rows for high-speed and SuperSpeed hubs for one controller. `attach_store()` parses port, socket fd, remote device ID, and speed; validates bounds and speed; looks up the socket; creates RX/TX threads; initializes the target `vhci_device`; starts threads; and calls `rh_port_connect()`. `detach_store()` maps a global port to controller/root-hub port and schedules a down event. Attribute-group init allocates all status attributes based on `vhci_num_controllers`.

## Dependencies
The file depends on kernel sysfs, platform-device data, socket fd lookup, kthreads, Spectre index masking via `array_index_nospec()`, USB speed definitions, and VHCI shared state.

## Integration Points
`vhci_hcd.c` creates/removes the attribute group during HCD start/stop. `attach_store()` launches `vhci_rx_loop()` and `vhci_tx_loop()` and connects the emulated root-hub port. `detach_store()` uses `usbip_event_add()` to trigger VHCI shutdown.

## Risks
Sysfs writes are the trust boundary from userspace; invalid ports and speeds must be rejected before indexing arrays. Socket ownership transfers to kernel threads and must be balanced on every error path. Status output intentionally exposes sockfd instead of kernel socket pointers to avoid address leaks.

## Test and Build Signals
Build signals include successful dynamic attribute allocation and group creation. Runtime signals include correct `nports`, status rows for every configured controller/hub, attach creating RX/TX threads and causing enumeration, detach disconnecting ports, and `-EBUSY` when attaching to an occupied port.
