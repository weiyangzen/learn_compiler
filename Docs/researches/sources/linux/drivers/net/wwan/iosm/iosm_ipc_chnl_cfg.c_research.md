# Research: sources/linux/drivers/net/wwan/iosm/iosm_ipc_chnl_cfg.c

## Purpose
`iosm_ipc_chnl_cfg.c` defines the static IPC channel configuration table for the Intel IOSM modem driver and provides a lookup API to copy one channel's pipe, descriptor, buffer, port type, and interrupt accumulation settings.

## Important APIs and Data Structures
The exported function is `ipc_chnl_cfg_get(struct ipc_chnl_cfg *chnl_cfg, int index)`. The key static data is `modem_cfg[]`, an array of `struct ipc_chnl_cfg` entries for IP mux, RPC, IAT0, trace, IAT1, loopback, MBIM, and flash/coredump channels. Constants define downlink buffer sizes, transfer descriptor counts, and accumulation backoff values.

## Control Flow
`ipc_chnl_cfg_get()` first checks `index >= ARRAY_SIZE(modem_cfg)` and returns `-ECHRNG` on overflow. It sets `accumulation_backoff` to `IRQ_ACC_BACKOFF_MUX` for `IPC_MEM_MUX_IP_CH_IF_ID`; all other channels use `IRQ_ACC_BACKOFF_OFF`. It then copies fields from the indexed table entry into the caller-provided output structure.

## Dependencies
The file includes Linux WWAN definitions for port types and `iosm_ipc_chnl_cfg.h` for the structure and channel IDs. It uses pipe and mux constants visible through the included IOSM mux header.

## Integration Points
Other IOSM components use this lookup to open/control data channels consistently. In the listed set, `iosm_ipc_devlink.c` calls `ipc_chnl_cfg_get()` for `IPC_MEM_CTRL_CHL_ID_7`, the flash/coredump channel, during devlink initialization.

## Risks
There is no negative-index guard; a negative `index` would pass the upper-bound check and index before `modem_cfg`. Callers must pass valid non-negative channel IDs. The table reserves element zero for flash per comment, but the visible table's element zero is IP mux and flash/coredump appears at channel ID 7, so comments and table semantics should be reconciled before changes.

## Test/Build Signals
Build signals include valid `WWAN_PORT_*` constants and IOSM mux constants. Unit-style validation should call every valid index and verify pipe IDs, descriptor counts, buffer sizes, port types, and mux accumulation backoff. Negative-index handling is a test gap in this snapshot.
