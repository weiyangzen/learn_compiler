# Research: sources/linux/drivers/hid/intel-ish-hid/ishtp/bus.h

## Purpose
This header declares the public internal API for the ISHTP client bus. It defines the ISHTP client device wrapper and exports bus, messaging, reset, receive, and DMA-selection helpers used by IPC and client drivers.

## Important APIs/Data Structures
- `struct ishtp_cl_device` embeds `struct device` and links it to the parent `ishtp_device`, firmware client info, bus list, event work, driver data, reference count, and event callback.
- Bus/client APIs include `ishtp_bus_new_client()`, `ishtp_cl_device_bind()`, and `ishtp_cl_bus_rx_event()`.
- Message APIs include `ishtp_send_msg()` for multi-fragment send and `ishtp_write_message()` for single-fragment send.
- Reset/receive APIs include `ishtp_recv()`, `ishtp_reset_handler()`, and `ishtp_reset_compl_handler()`.
- `ishtp_use_dma_transfer()` exposes module-param-controlled DMA selection.
- `ishtp_fw_cl_by_uuid()` locates firmware clients by GUID.

## Control Flow
The header defines entry points for three directions of flow: hardware IPC calls into `ishtp_recv()` and reset handlers, HBM enumeration calls `ishtp_bus_new_client()`, and client drivers send messages or receive queued events through the bus/client APIs.

## Dependencies
- Linux device model and module device table declarations.
- Public Intel ISH client interface for shared ISHTP types.
- Forward declarations for ISHTP core structures and message headers.

## Integration Points
- Included by `bus.c` and consumers that need to talk to the ISHTP bus.
- Defines the object passed to HID and firmware-loader client probe/remove/reset callbacks.
- Provides the transport send API used by client and protocol code.

## Risks
- `struct ishtp_cl_device` is shared across bus and client drivers; field semantics such as `reference_count` and `event_cb` must remain coordinated.
- Event callback scheduling depends on `event_work` being initialized before events are raised.
- Forward declarations hide ownership details, so misuse can occur if callers assume more lifecycle guarantees than the bus provides.

## Test/Build Signals
- Compile-time users validate the exported ISHTP bus surface.
- Bus device modalias and client-driver registration depend on this structure and the IDs in included mod_devicetable types.
- Runtime validation comes from successful client enumeration, binding, messaging, and reset recovery.
