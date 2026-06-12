# Research: sources/linux/drivers/usb/usbip/vhci_hcd.c

## Purpose
This file implements the USB/IP virtual host controller driver. It emulates USB2 and USB3 root hubs, accepts URBs from the USB core, forwards them over USB/IP, handles unlink semantics, and manages platform-device/HCD lifecycle.

## Important APIs and Data Structures
It defines global `vhci_num_controllers` and `vhcis`, the `vhci_hc_driver`, root-hub helpers `rh_port_connect()` and `rh_port_disconnect()`, HCD callbacks for hub status/control, URB enqueue/dequeue, start/stop, suspend/resume, and platform driver init/exit. It operates on `struct vhci`, `struct vhci_hcd`, `struct vhci_device`, `struct vhci_priv`, and `struct vhci_unlink`.

## Control Flow
Module init registers a platform driver and creates one or more `vhci_hcd` platform devices. Probe creates a primary USB2 HCD and a shared USB3 HCD. HCD start initializes per-port `vhci_device` state and creates sysfs attributes on the first primary HCD. Sysfs attach connects a root-hub port; enumeration URBs are handled specially for device address setup, while normal URBs are wrapped in `vhci_priv` and queued for TX. Dequeue either gives back locally if disconnected or queues a USB/IP unlink command. Event shutdown stops threads, closes sockets, cleans unlink lists, and disconnects the root-hub port.

## Dependencies
The file depends on USB HCD core, platform devices, sysfs attribute setup from `vhci_sysfs.c`, USB/IP common/event helpers, kthreads, sockets, and PM helpers.

## Integration Points
`vhci_sysfs.c` triggers attach/detach. `vhci_tx.c` drains `priv_tx` and `unlink_tx`. `vhci_rx.c` completes `priv_rx` and `unlink_rx`. USB core interacts through `struct hc_driver`.

## Risks
Root-hub emulation and enumeration shortcuts must match USB core expectations. URB lifetime across HCD, TX, RX, unlink, and connection teardown is delicate. Suspend is refused while ports are connected. The source snapshot contains duplicated or unmatched comment/brace fragments around hub control/dequeue, which are build risks in this corpus.

## Test and Build Signals
Build signals include successful `vhci-hcd` linkage and HCD registration. Runtime signals include `vhci_hcd.N` platform devices, USB2/USB3 root hubs, sysfs status/attach/detach files, remote devices enumerating after attach, URBs completing through USB/IP, and clean detach/removal without leaked pending URBs.
