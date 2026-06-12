# Research: sources/linux/drivers/usb/mtu3/mtu3_gadget.c

## Purpose
This file implements the USB gadget API surface for MTU3 non-control endpoints and UDC lifecycle. It maps gadget endpoint operations to MTU3 endpoint configuration and QMU DMA transfers.

## Important APIs and Data Structures
The file defines `mtu3_ep_ops`, `mtu3_gadget_ops`, request allocation/free helpers, request completion, endpoint enable/disable, queue/dequeue, halt/wedge, pullup, wakeup, UDC start/stop, endpoint initialization, and gadget event callbacks.

## Control Flow
Endpoint enable validates descriptors, computes interval/burst/mult settings by negotiated speed, configures hardware, allocates a GPD ring, and starts QMU. Queue maps the request for DMA, prepares transfer state, links it to the endpoint list, inserts a GPD, and resumes QMU. Dequeue flushes QMU and completes the request. UDC start binds a gadget driver and starts hardware in peripheral-only mode; UDC stop disconnects, nukes requests, clears the driver, and stops hardware when appropriate.

## Dependencies
The file depends on USB gadget core APIs, MTU3 core endpoint helpers, QMU helpers from the sibling QMU implementation, runtime PM, trace hooks, and the shared lock in `struct mtu3`.

## Integration Points
`mtu3_gadget_setup()` is called by `ssusb_gadget_init()` to register the UDC. Non-control endpoint ops are referenced by endpoint objects initialized here; EP0 uses the separate `mtu3_ep0_ops`. Gadget-driver callbacks are invoked during suspend, resume, disconnect, reset, setup, and request completion.

## Risks
Request length checks depend on QMU descriptor limits and Gen2-compatible extended lengths. Completion drops `mtu->lock` around `usb_gadget_giveback_request()`, requiring callers to expect lock release/reacquire. Halt cannot be set while a request is active, and ISO endpoints cannot be halted.

## Test and Build Signals
Runtime signals include UDC registration, gadget-driver bind/unbind, endpoint enable/disable through composite functions, successful DMA mapping and QMU descriptors for queued requests, correct request completion statuses, remote wakeup behavior, and clean disconnect with all endpoint queues drained.
