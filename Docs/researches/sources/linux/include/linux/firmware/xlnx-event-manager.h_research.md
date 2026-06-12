# Research: sources/linux/include/linux/firmware/xlnx-event-manager.h

## Purpose
This header declares the AMD/Xilinx event manager registration API. It lets clients subscribe to firmware callback events associated with PM callback ids, node ids, and event ids.

## Important APIs/Data Structures
- `CB_MAX_PAYLOAD_SIZE` defines the maximum callback payload words.
- `EVENT_SUBSYSTEM_RESTART`, `PM_DEV_ACPU_0_0`, and `PM_DEV_ACPU_0` are exported event/node constants.
- `event_cb_func_t` is a callback receiving a `u32` payload and caller data.
- `xlnx_register_event()` registers a callback with callback type, node id, event id, wake behavior, callback, and private data.
- `xlnx_unregister_event()` removes a matching callback registration.

## Control Flow
Clients register interest in a firmware event, optionally mark it as wake-capable, then receive callback invocations when the event manager dispatches matching firmware notifications. Unregistration must use the same identifying callback parameters.

## Dependencies
The header depends on `xlnx-zynqmp.h` for `enum pm_api_cb_id` and firmware type definitions. It is available only when `CONFIG_XLNX_EVENT_MANAGER` is reachable; otherwise registration functions return `-ENODEV`.

## Integration Points
The event manager sits above the ZynqMP/Versal firmware callback channel and below subsystem drivers that need restart, error, or power-management notifications.

## Risks
Callbacks must tolerate the fixed payload size and interpret event-specific payload layout correctly. A disabled event-manager build returns `-ENODEV`, so consumers must handle unavailable notifications. Wake registration can affect power behavior if event ids or node ids are wrong.

## Test/Build Signals
Compile clients with reachable and unreachable `CONFIG_XLNX_EVENT_MANAGER`. Runtime checks include successful registration return codes, callback delivery with expected payloads, wake event behavior, and successful unregistration without stale callbacks.
