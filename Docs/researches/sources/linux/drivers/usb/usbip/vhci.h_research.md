# Research: sources/linux/drivers/usb/usbip/vhci.h

## Purpose
This header defines the private interface and state model for the USB/IP virtual host controller driver. It describes virtual ports, pending URBs, unlink requests, root-hub sizing, controller state, and cross-file function prototypes.

## Important APIs and Data Structures
`struct vhci_device` represents one virtual root-hub port with remote `devid`, speed, `rhport`, embedded `usbip_device`, pending submit/unlink lists, and TX waitqueue. `struct vhci_priv` is stored in `urb->hcpriv` for pending URBs. `struct vhci_unlink` tracks unlink command sequence and target sequence. `struct vhci` groups high-speed and SuperSpeed HCDs; `struct vhci_hcd` stores port status, resume timeout, sequence number, and per-port devices.

## Control Flow
The header defines how global port numbers map to controller and root-hub port indices. Submit URBs move from `priv_tx` to `priv_rx`; unlink records move from `unlink_tx` to `unlink_rx`. HCD code owns root-hub connection state, TX code sends queued commands, RX code completes queued URBs.

## Dependencies
It depends on USB core, USB HCD APIs, sysfs, lists, spinlocks, waitqueues, and `usbip_common.h`.

## Integration Points
`vhci_hcd.c` implements HCD and root-hub behavior, `vhci_sysfs.c` implements attach/detach/status controls, `vhci_tx.c` sends commands, and `vhci_rx.c` receives replies. `rh_port_connect()` is called by sysfs attach after socket handoff.

## Risks
Array sizing depends on `CONFIG_USBIP_VHCI_HC_PORTS` and `CONFIG_USBIP_VHCI_NR_HCS`; bounds checks must match helper mappings. `vdev_to_vhci_hcd()` relies on pointer arithmetic from `rhport`. List ownership is concurrency-sensitive because HCD, RX, TX, sysfs, and event-handler paths all touch pending state.

## Test and Build Signals
Build signals include consistent structure offsets with HCD private data and all `vhci_*` prototypes resolving. Runtime signals include expected `nports`, correct port-to-controller mapping, URB sequence tracking, and clean movement of pending URBs/unlinks across TX/RX lists.
