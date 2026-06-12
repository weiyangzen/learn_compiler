# Research: sources/linux/drivers/gpu/drm/amd/ras/rascore/ras_cmd.h

## Purpose

This header defines rascore's command protocol: command ID ranges, response codes, the common command envelope, device handles, and request/response payload structures for RAS queries, injection, bad pages, address translation, CPER, batch traces, auto-update, and ECC status.

## Important APIs/Data Structures

- Command namespace enums include `ras_cmd_interface_type`, `ras_cmd_id_range`, `ras_cmd_id`, `ras_cmd_response`, and `ras_error_type`.
- `struct ras_cmd_ctx` is the packed command envelope with magic, command/platform version fields, command ID/result, input/output sizes, fixed input buffer, and flexible output buffer.
- `struct ras_cmd_func_map` maps command IDs to handler functions.
- Payload structs cover block ECC status, error injection, device info, bad-page records/groups, interface info, safe framebuffer ranges, framebuffer address translation, topology, CPER snapshots/records, batch trace snapshots/records, command auto-update, address checks, retired-address conversion, and all-block ECC status.
- Public functions include `ras_cmd_init()`, `ras_cmd_fini()`, `rascore_handle_cmd()`, `ras_cmd_query_interface_info()`, `ras_cmd_translate_soc_pa_to_bank()`, and `ras_cmd_translate_bank_to_soc_pa()`.

## Control Flow

- A caller fills `ras_cmd_ctx`, including `cmd_id`, `input_size`, and input payload.
- A command dispatcher selects a handler through a `ras_cmd_func_map`, fills `cmd_res`, writes output payload bytes, and updates `output_size`.
- Command ranges partition common, AMDGPU, MXGPU, and MXGPU VF command IDs.

## Dependencies

- Includes `ras.h`, `ras_eeprom.h`, `ras_log_ring.h`, and `ras_cper.h`.
- Payloads depend on rascore block/error enums, EEPROM bad-page record formats, log-ring batch trace data, and CPER record concepts.
- Uses packed layout and fixed-size fields suitable for command-buffer exchange.

## Integration Points

- Used by rascore command implementation, AMDGPU manager command wrappers, and virtual RAS command transport.
- Defines the shared wire-like structure for PF/local and VF/remote RAS commands.
- Provides address translation and query structures consumed by AMDGPU-specific command handlers.

## Risks

- Struct layout and enum values are protocol-critical; changing them can break callers or remote VF/PF command exchange.
- The fixed `RAS_CMD_MAX_IN_SIZE` and flexible output buffer require explicit size validation in handlers.
- Command ID range overlap would route requests to the wrong layer.
- The response enum includes legacy spelling such as `RAS_CMD__ERROR_UKNOWN_CMD`, so callers must use the exact symbol.

## Test/Build Signals

- Build signal: command handlers and manager wrappers compile with all payload definitions.
- Runtime signal: interface query reports the expected version, and command handlers set valid output sizes within caller buffers.
- Failure signal: invalid magic/version/size responses or VF/PF command disagreement indicate protocol layout drift.
