# Research: sources/linux/drivers/gpu/drm/amd/ras/rascore/ras_cmd.c

## Purpose

This file implements rascore's common RAS command handlers. It manages device handles, ECC-status queries, bad-page queries/clears, error-count resets, CPER and batch trace retrieval, error injection through PSP/TA, interface queries, and framebuffer address translation helpers.

## Important APIs/Data Structures

- `ras_cmd_init()` and `ras_cmd_fini()` add/remove the current rascore device from the command manager list.
- `rascore_handle_cmd()` dispatches common command IDs through `ras_cmd_maps[]`.
- Public helpers include `ras_cmd_query_interface_info()`, `ras_cmd_translate_soc_pa_to_bank()`, and `ras_cmd_translate_bank_to_soc_pa()`.
- Command handlers consume payload structs from `ras_cmd.h`, including ECC, bad pages, CPER, batch trace, safe address, translation, and injection request/response types.
- `RAS_CMD_MAJOR_VERSION`, `RAS_CMD_MINOR_VERSION`, and `RAS_CMD_VERSION` define the command interface version reported to callers.

## Control Flow

- Device add/remove maintains a command manager entry with a magic device handle.
- `rascore_handle_cmd()` searches `ras_cmd_maps[]` for `cmd->cmd_id`, validates and runs the handler, or returns unknown-command status.
- ECC and bad-page handlers validate input sizes, call rascore subsystem helpers, fill response structs, and set `cmd->output_size`.
- CPER and batch trace handlers read from rascore CPER/log-ring storage and support snapshot/record style retrieval.
- Injection maps rascore command block/error types to RAS TA enums and delegates to PSP/TA injection support.
- Address translation helpers delegate to rascore UMC address conversion routines.

## Dependencies

- Depends on rascore subsystem APIs for ACA/ECC counts, UMC bad pages/address translation, EEPROM clearing, log ring, CPER, PSP/TA injection, and command manager state.
- Uses `ras_cmd.h` payload definitions and `ras.h` block/error enums.
- Requires platform callbacks for operations that touch hardware or firmware through rascore subsystems.

## Integration Points

- Called by `amdgpu_ras_submit_cmd()` after AMDGPU-specific command handlers decline a command.
- Provides the common command set shared by PF/local RAS and virtual RAS command protocols.
- Exposes interface/version information to external command front ends.

## Risks

- Input-size validation is per-command; missing or incorrect checks can allow malformed command buffers.
- Command response status and transport status are separate in the AMDGPU manager path, so callers must inspect both layers.
- PSP/TA injection block/error mappings must stay aligned with firmware definitions.
- Snapshot/record retrieval can race with new log entries if callers assume a static log without using snapshot metadata.

## Test/Build Signals

- Build signal: links with rascore UMC, ACA, PSP, CPER, log-ring, and EEPROM helpers.
- Runtime signal: `RAS_CMD__QUERY_INTERFACE_INFO`, ECC status, bad-page, CPER, batch trace, and injection commands return expected `cmd_res` and output sizes.
- Failure signal: `RAS_CMD__ERROR_INVALID_INPUT_SIZE`, unknown command, or generic error responses isolate command contract or subsystem backend issues.
