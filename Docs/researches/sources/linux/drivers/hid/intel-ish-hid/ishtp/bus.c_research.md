# Research: sources/linux/drivers/hid/intel-ish-hid/ishtp/bus.c

## Purpose
This file implements the ISHTP client bus. It receives and sends ISHTP messages through hardware ops, enumerates firmware clients as Linux bus devices, matches ISHTP client drivers by GUID, dispatches client RX events, and coordinates reset/removal behavior.

## Important APIs/Data Structures
- `ishtp_cl_bus_type` defines the `ishtp` bus with match/probe/remove/PM/uevent callbacks.
- `struct ishtp_cl_device` instances represent firmware clients on the bus.
- Exported messaging APIs are `ishtp_send_msg()` and `ishtp_write_message()`.
- Firmware-client lookup helpers include `ishtp_fw_cl_by_uuid()`, `ishtp_fw_cl_get_client()`, `ishtp_get_fw_client_id()`, and `ishtp_fw_cl_by_id()`.
- Driver/device helpers include `ishtp_cl_driver_register()`, `ishtp_register_event_cb()`, `ishtp_get_device()`, `ishtp_put_device()`, driver-data accessors, and device accessors.
- Reset helpers are `ishtp_reset_handler()`, `ishtp_reset_compl_handler()`, and exported `ish_hw_reset()`.

## Control Flow
Incoming hardware messages enter `ishtp_recv()`, which reads the ISHTP header, syncs firmware clock, validates fragment length, and dispatches to HBM, fixed-client, or normal client handlers based on host and firmware addresses. Outgoing messages are wrapped with an IPC header via hardware ops and sent through the hardware write callback.

HBM enumeration calls `ishtp_bus_new_client()`, which creates or updates an `ishtp_cl_device` named by firmware UUID, registers it on the bus, and triggers driver probe when a matching `ishtp_cl_driver` exists. Client RX paths call `ishtp_cl_bus_rx_event()`, which queues work to invoke a registered event callback. Reset handling marks the device resetting, clears read queues, removes or disconnects clients for warm reset, frees DMA buffers and firmware client tables as appropriate, then reset completion restarts HBM discovery.

## Dependencies
- Linux module, bus/device model, attributes, PM, workqueue, list, slab, and uevent APIs.
- ISHTP internal headers `ishtp-dev.h`, `client.h`, and `hbm.h`.
- Hardware ops supplied by `ipc.c`.

## Integration Points
- PCI/IPC driver starts ISHTP and calls reset handlers through hardware management events.
- HID and firmware-loader clients register `ishtp_cl_driver` instances on this bus.
- HBM code populates firmware client tables consumed by bus device creation.
- Client buffer and connection code supplies RX ring events and client state.

## Risks
- `ishtp_cl_driver_register()` returns `-ENODEV` until at least one ISHTP device has been registered, so init ordering matters.
- Device reference counting is local integer state, not the kernel device refcount; warm reset behavior depends on clients updating it correctly.
- Reset/removal walks client and device lists under spinlocks and temporarily drops locks around `device_unregister()`.
- `ishtp_device_ready` is global, which assumes simple readiness semantics across potential devices.
- Event callbacks are nulled and work cancelled during remove/reset to avoid use-after-free, but callback users must still handle disconnect state.

## Test/Build Signals
- Builds as part of `intel-ishtp.o` and registers the `ishtp` bus at module init.
- Sysfs `modalias` and uevent `MODALIAS=ishtp:*` support module matching.
- Runtime diagnostics include bad ISHTP length drops, device registration failures, and reset/removal behavior.
- Module parameter `ishtp_use_dma` exposes a test/configuration signal for DMA transfer selection.
