# Research: sources/linux/include/linux/usb.h

## Purpose
This is the main host-side Linux USB driver API header. It models devices, configurations, interfaces, endpoints, drivers, URBs, synchronous messages, scatter-gather requests, pipes, notifications, and power-management helpers.

## Important APIs/Data Structures
Key structures include `usb_host_endpoint`, `usb_host_interface`, `usb_interface`, `usb_interface_cache`, `usb_host_config`, `usb_host_bos`, `usb_bus`, `usb_device`, `usb_driver`, `usb_device_driver`, `usb_class_driver`, `urb`, `usb_anchor`, and `usb_sg_request`. APIs cover endpoint discovery, driver registration, interface claiming, PM/autopm, LPM/LTM, streams, URB lifecycle, coherent/noncoherent allocation, control/bulk/interrupt messages, descriptor/string/configuration requests, and pipe creation.

## Control Flow
Usbcore parses descriptors into device/config/interface/endpoint hierarchies, matches interfaces or devices to registered drivers, and drivers submit URBs asynchronously or use synchronous wrappers. URBs move from driver ownership to HCD ownership and complete in interrupt context. PM helpers gate autosuspend, resets, LPM, and offload usage.

## Dependencies
It depends on mod device tables, `usb/ch9.h`, driver model, lists, krefs, completions, locks, runtime PM, scatterlists, and many kernel subsystems under `__KERNEL__`.

## Integration Points
Every host USB class/vendor driver, usbfs minor user, HCD-facing endpoint path, and notifier consumer integrates through this header.

## Risks
URB buffer DMA rules, completion context, endpoint/pipe encoding, locking around reset and interface claiming, and PM reference balancing are common bug sources.

## Test/Build Signals
Signals include all USB host driver builds, enumeration tests, descriptor parsing, URB submit/unlink/kill tests, autosuspend/reset tests, and usbcore selftests or hardware hotplug runs.
