# Research: sources/linux/drivers/net/wwan/iosm/iosm_ipc_chnl_cfg.h

## Purpose
`iosm_ipc_chnl_cfg.h` declares the IOSM IPC channel configuration structure, channel ID enum, trace-channel sizing constants, and the channel lookup API.

## Important APIs and Data Structures
`enum ipc_channel_id` assigns IDs for one IP channel and seven control channels. `struct ipc_chnl_cfg` contains interface ID, uplink/downlink pipe IDs, uplink/downlink transfer descriptor counts, downlink buffer size, WWAN subsystem port type, and accumulation backoff. The public API is `ipc_chnl_cfg_get()`. Trace constants are `IPC_MEM_TDS_TRC` and `IPC_MEM_MAX_DL_TRC_BUF_SIZE`.

## Control Flow
The header defines no runtime logic, but it establishes that callers request configuration by channel index and receive a populated `struct ipc_chnl_cfg`.

## Dependencies
It includes `iosm_ipc_mux.h`, which supplies mux-related pipe and descriptor constants used by the implementation. The implementation also needs Linux WWAN port type values.

## Integration Points
`iosm_ipc_chnl_cfg.c` implements the API. `iosm_ipc_devlink.c` uses the structure to open the flash/coredump devlink channel through lower IOSM memory operations. Other IOSM source files in the module can use the same API for AT, RPC, MBIM, trace, loopback, and IP mux channels.

## Risks
The enum values are positional and must stay aligned with the implementation table. Adding, removing, or reordering channels requires coordinated updates to `modem_cfg[]` and all callers. Because `wwan_port_type` is stored as `u32`, type mismatches with WWAN enums will not be caught strongly by the compiler.

## Test/Build Signals
Build validation should ensure all included mux symbols resolve. Behavioral validation should compare enum IDs with `modem_cfg[]` rows and verify channel lookup for every `IPC_MEM_*_CHL_ID_*` value.
