# Research: sources/linux/tools/usb/ffs-aio-example/simple/host_app/test.c

## Purpose
This libusb host program continuously exchanges data with the simple FunctionFS AIO gadget example.

## Important APIs/Data Structures
`struct test_state` holds libusb discovery/open state and kernel-driver detach state. `test_init()` initializes libusb, finds VID/PID `0x1d6b:0x0105`, opens the device, and claims interface 0. `test_exit()` releases and restores resources.

## Control Flow
After initialization, `main()` reads configuration descriptor zero, obtains the first two endpoint addresses from interface 0 altsetting 0, and loops forever. Each iteration performs a bulk transfer from the IN endpoint into a static buffer, then a bulk transfer to the OUT endpoint using the same buffer, both with 500 ms timeouts.

## Dependencies
It depends on libusb-1.0 and a matching FunctionFS gadget. The user must have permission to access and claim the USB interface.

## Integration Points
It is the host counterpart to `aio_simple.c`, which advertises two bulk endpoints and services them through AIO.

## Risks
The endpoint order is assumed rather than checked for direction. Transfer return codes are ignored in the main loop, so disconnects or stalls may spin silently. Normal cleanup is unreachable because the loop has no exit condition.

## Test/Build Signals
Build via the adjacent Makefile. Runtime evidence is mostly on the device-side program, which prints submissions and completions while this host loop drives transfers.
