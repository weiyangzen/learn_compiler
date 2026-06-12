# Research: sources/linux/tools/usb/ffs-aio-example/multibuff/host_app/test.c

## Purpose
This host-side libusb program continuously reads bulk data from the multibuffer FunctionFS AIO gadget example.

## Important APIs/Data Structures
`struct test_state` stores the selected libusb device, context, handle, and whether a kernel driver was detached. `test_init()` discovers and opens the gadget. `test_exit()` releases resources. Constants identify vendor `0x1d6b`, product `0x0105`, and buffer length 8192.

## Control Flow
Initialization opens libusb, scans devices for the expected VID/PID, opens it, claims interface 0, detaching and later reattaching a kernel driver if needed. `main()` retrieves config descriptor zero, selects the first endpoint address from interface 0 altsetting 0, and loops forever issuing `libusb_bulk_transfer()` reads with a 500 ms timeout.

## Dependencies
It depends on libusb-1.0, a visible USB gadget with matching IDs, and permission to claim the interface.

## Integration Points
It pairs with `aio_multibuff.c`, which exposes a vendor-specific FunctionFS interface and streams IN transfers.

## Risks
The config descriptor is not freed, and the infinite loop makes `test_exit()` unreachable under normal operation. The code assumes endpoint zero in the descriptor is the desired IN endpoint and ignores transfer errors/timeouts.

## Test/Build Signals
Build via the adjacent Makefile. Runtime activity is visible through successful repeated bulk transfers; errors are mostly printed during initialization.
