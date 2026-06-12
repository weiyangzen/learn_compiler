# Research: sources/linux/drivers/usb/usbip/vudc.h

## Purpose
This header defines the private state and interfaces for the USB/IP virtual USB device controller. It models a software gadget controller whose transfers are carried over USB/IP.

## Important APIs and Data Structures
`struct vep` wraps a gadget endpoint with type, name, descriptor, request queue, halt/wedge flags, and ep0 setup state. `struct vrequest` wraps `usb_request`. `struct urbp` associates a network URB with an endpoint, queue node, sequence, transfer type, and freshness flag. `struct vudc` contains the gadget, gadget driver, platform device, descriptors, embedded `usbip_device`, transfer timer, endpoint array, address/status state, URB and TX queues, locks, and connection flags.

## Control Flow
The header defines queue item types `TX_UNLINK` and `TX_SUBMIT`, transfer timer states, and prototypes for sysfs, TX, RX, transfer timer, and device-management files. Endpoint requests flow from gadget drivers into endpoint queues, are matched to USB/IP URBs, and responses are enqueued to TX.

## Dependencies
It depends on platform devices, USB gadget APIs, USB descriptors, lists, timers, timekeeping, sysfs, and `usbip_common.h`.

## Integration Points
`vudc_dev.c` implements gadget and endpoint ops plus platform probe/remove. Other VUDC files named in the Makefile implement sysfs socket control, RX/TX loops, descriptor extraction, and transfer scheduling using the structures declared here.

## Risks
Endpoint, request, URB, and TX queues are shared across gadget-driver callbacks and USB/IP network threads, so lock ownership must be precise. The device presents many flexible endpoints, increasing the chance of descriptor/endpoint mismatch. VUDC status uses some SDEV-style status constants despite being its own role.

## Test and Build Signals
Build signals include all VUDC object files agreeing on these structures and prototypes. Runtime signals include gadget driver binding, endpoint enable/disable, request queueing/dequeueing, descriptor caching, USB/IP socket attach via sysfs, and TX/RX loops moving `urbp` items through the declared queues.
