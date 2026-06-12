# Research: sources/linux/tools/usb/ffs-aio-example/simple/device_app/aio_simple.c

## Purpose
`aio_simple.c` is a FunctionFS gadget-side example using Linux AIO to keep one bulk IN write and one bulk OUT read outstanding.

## Important APIs/Data Structures
It defines packed FunctionFS v2 descriptors and strings, endian-safe `cpu_to_le16/32` macros for initializers, `display_event()`, `handle_ep0()`, and an AIO/eventfd-driven `main()` loop. It uses two endpoint fds, two buffers, and two iocbs.

## Control Flow
`main()` opens the FunctionFS directory, writes descriptors and strings to `ep0`, opens `ep1` and `ep2`, creates an AIO context for two requests, creates an eventfd, allocates buffers/iocbs, then waits on `ep0` and eventfd via `select()`. Once FunctionFS sends ENABLE, it submits a write on endpoint 1 and a read on endpoint 2 whenever each side is idle, and completion events clear the pending flags.

## Dependencies
It depends on FunctionFS endpoint files, libaio, eventfd/select, Linux USB FunctionFS headers, and a gadget setup that binds the function.

## Integration Points
The simple host app finds the gadget with libusb and performs matching bulk IN and OUT transfers. This file demonstrates bidirectional asynchronous endpoint handling.

## Risks
`ready` is not explicitly initialized before the event loop. Allocation failures for buffers and iocbs are not checked. Completion processing assumes endpoint fd identity is enough to distinguish request direction.

## Test/Build Signals
Compile with libaio. Runtime requires a mounted FunctionFS instance and a host exercising both endpoints; console output shows submitted requests and completion results.
