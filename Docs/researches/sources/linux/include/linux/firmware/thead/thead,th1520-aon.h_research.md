# Research: sources/linux/include/linux/firmware/thead/thead,th1520-aon.h

## Purpose
This header defines the T-Head TH1520 always-on firmware RPC interface. It supplies service/function ids, packed message header layout, helper macros for header bitfields, power mode constants, power-domain ids, and public calls for initializing and using an AON channel.

## Important APIs/Data Structures
- `AON_RPC_MSG_MAGIC`, `TH1520_AON_RPC_VERSION`, and `TH1520_AON_RPC_MSG_NUM` define protocol constants.
- Service enums cover PM, MISC, AVFS, SYS, WDG, and LPM services.
- Function enums define per-service operations such as watchdog start/stop/ping, low-power mode requests, power-resource operations, and system reserve-memory requests.
- `struct th1520_aon_rpc_msg_hdr` is a packed four-byte RPC header: version, size, service, and function.
- `struct th1520_aon_rpc_ack_common` extends the header with `err_code`.
- `RPC_GET_*` and `RPC_SET_*` macros encode service id, message type, and ack type inside the `svc` byte.
- `th1520_aon_init()`, `th1520_aon_deinit()`, `th1520_aon_call_rpc()`, and `th1520_aon_power_update()` form the public API.

## Control Flow
A client initializes an AON channel for its device, constructs a service-specific packed message with the common header, invokes `th1520_aon_call_rpc()`, and interprets the ack/error payload. Power-domain users can use `th1520_aon_power_update()` for common on/off control.

## Dependencies
The header depends on Linux device and type definitions. The channel type is intentionally opaque.

## Integration Points
It is shared by TH1520 platform drivers needing always-on controller services, especially watchdog, low-power, miscellaneous control, and power-domain operations.

## Risks
The bitfield macros OR values into the header without clearing previous bits, so callers must start from a zeroed header or manage replacement carefully. Packed message sizes must match firmware expectations. Resource ids and power-mode constants are board/SoC protocol values and should not be invented by consumers.

## Test/Build Signals
Build users should verify packed structure use and no missing declarations. Runtime signals are successful AON channel initialization, RPC ack `err_code` values, and observed power-domain state changes through `th1520_aon_power_update()`.
