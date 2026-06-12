# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/fw/api/debug.h

## Purpose

This header defines firmware debug command IDs and payloads for error responses, shared memory configuration, MFUART notifications, trace markers, debug memory access, DBGC control, buffer allocation, DRAM descriptors, host event configuration, dump completion, TAS status, and firmware debug token configuration.

## Important APIs/data structures

- `enum iwl_debug_cmds` names debug group operations such as LMAC/UMAC read/write, host event config, DBGC suspend/resume, buffer allocation, TAS status, dump complete, and MFU assert dump.
- `struct iwl_error_resp` reports firmware command errors.
- `struct iwl_shared_mem_cfg_v2`, `iwl_shared_mem_lmac_cfg`, and `iwl_shared_mem_cfg` report firmware shared-memory/FIFO layout.
- MFUART structures report loader status and assert dump chunks.
- `struct iwl_dbg_mem_access_cmd` and `iwl_dbg_mem_access_rsp` implement debug memory read/write.
- `struct iwl_buf_alloc_cmd`, `iwl_dram_info`, and `iwl_dbgc1_info` describe debug buffer allocations.
- TAS and firmware debug-token structures expose TAS runtime state and LDBG config.

## Control flow

Debug callers send grouped debug commands, then parse status-bearing responses or asynchronous notifications. Shared memory config is queried after firmware startup. Memory access commands specify op/address/length and receive status/data. Dump collection sends buffer allocation before capture and optional dump-complete notification after collection.

## Dependencies

It includes `dbg-tlv.h` for allocation IDs, buffer locations, and time-point values. It also relies on endian kernel types, firmware command IDs, and debug/dump infrastructure elsewhere in iwlwifi.

## Integration points

Firmware crash handling, debugfs/devcoredump collection, tracing markers, TAS diagnostics, MFUART reporting, and shared-memory initialization use these payloads. Error responses are a cross-cutting signal for malformed or unsupported host commands.

## Risks

Debug memory access can expose invalid/locked/hidden regions and must honor firmware status. Shared-memory structure versions differ by capability; parsing the wrong version can corrupt FIFO sizing. Flexible-array notifications need payload length checks, especially MFU dump chunks and memory responses.

## Test/build signals

Build signals include debug and dump code compiling with INI TLV definitions. Runtime signals include valid shared memory configuration responses, successful marker acknowledgements, memory access status handling, completed firmware dumps, and useful `iwl_error_resp` logging when firmware rejects commands.
