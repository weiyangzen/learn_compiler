# Research: sources/linux/include/linux/peci.h

## Purpose
Defines the generic Platform Environment Control Interface (PECI) core object model: controllers, devices, requests, and controller operations.

## Important APIs/Data Structures
`PECI_REQUEST_MAX_BUF_SIZE` caps current command buffers at 32 bytes. `struct peci_controller_ops` exposes an `xfer()` callback. `struct peci_controller` embeds a device, operations pointer, bus mutex, and controller id. `devm_peci_controller_add()` registers a managed controller. `to_peci_controller()` and `to_peci_device()` convert embedded devices. `struct peci_device` records device model object, x86 VFM/revision/socket metadata, bus address, and deletion state. `struct peci_request` holds TX/RX buffers and lengths plus the target device.

## Control Flow
Controller drivers register a controller with operations. PECI client paths allocate/populate `peci_request`, then the core invokes `ops->xfer()` under `bus_lock` for the target address. Device drivers bind to `peci_device` objects and use higher-level helpers to construct requests.

## Dependencies
The header includes device-model, kernel, mutex, and type definitions.

## Integration Points
This is the base API for PECI controller drivers and CPU/platform PECI client helpers such as those declared in `peci-cpu.h`.

## Risks
The fixed 32-byte request buffer means new commands exceeding that size need API changes. Transfer serialization relies on implementations honoring `bus_lock`. The `deleted` flag and embedded device lifetimes must be respected to avoid use-after-free.

## Test/Build Signals
Build tests should cover controller/client drivers using the conversion helpers. Runtime tests should register a controller, bind a device, perform serialized transfers, and reject oversized requests.
