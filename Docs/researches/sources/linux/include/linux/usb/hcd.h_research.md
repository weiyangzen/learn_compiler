# Research: sources/linux/include/linux/usb/hcd.h

## Purpose
Declares USB host-controller-driver internals shared by usbcore and HCD implementations. It defines the `usb_hcd` object, hardware driver callback table, root-hub helpers, DMA buffer helpers, bandwidth timing helpers, TT support, monitor hooks, and bus/device enumeration entry points.

## Important APIs/Data Structures
`struct usb_hcd` embeds `struct usb_bus`, controller flags, root-hub state, PHY pointers, DMA pools, shared-primary HCD relationships, bandwidth locks, and private trailing storage. `struct hc_driver` is the HCD callback contract for reset/start/stop, IRQs, URB enqueue/dequeue, DMA mapping, endpoint lifecycle, root-hub operations, stream allocation, bandwidth checking, address/device setup, LPM, and port power. `struct usb_tt` and `struct usb_tt_clear` represent USB 2.0 transaction translators. USB monitor integration uses `struct usb_mon_operations`.

## Control Flow
Bus glue creates an HCD with `usb_create_hcd` or `usb_create_shared_hcd`, adds it with `usb_add_hcd`, and routes interrupts through `usb_hcd_irq`. Usbcore submits URBs through `usb_hcd_submit_urb`, links them to endpoints, lets the HCD enqueue them, and later completes them through `usb_hcd_giveback_urb`. Root-hub polling, hub control requests, device allocation, configuration, endpoint bandwidth changes, suspend/resume, and removal all pass through this interface.

## Dependencies
Available only under `__KERNEL__`. It depends on USB core types, Chapter 11 hub definitions, interrupt, IDR, rwsem, DMA pool, PCI conditionals, PM conditionals, and optional USB monitor support.

## Integration Points
This is the central integration layer for EHCI/OHCI/UHCI/xHCI-style drivers, PCI and platform bus glue, hub driver enumeration, usbmon tracing, PHY management, root-hub power management, and USB device authorization policy. Shared HCD support connects USB2/USB3 roothubs belonging to the same hardware.

## Risks
State flags are partly atomic bitfields and partly registration-time fields; misuse can race with IRQ, PM, or root-hub polling. Bandwidth scheduling requires strict add/drop/check/reset sequencing. DMA mapping overrides can corrupt transfers if not paired correctly. Root-hub and TT helpers are usbcore-internal and can deadlock or misaccount bandwidth if used outside intended paths.

## Test/Build Signals
Build signals include `CONFIG_USB_PCI`, `CONFIG_USB_PCI_AMD`, `CONFIG_USB_HCD_TEST_MODE`, `CONFIG_PM`, and `CONFIG_USB_MON`. Functional signals include URB submission/cancellation, endpoint disable/reset, hub control requests, root-hub suspend/resume, device enumeration, TT clear-buffer recovery, DMA buffer pool allocation, usbmon callbacks, and shared-HCD removal.
