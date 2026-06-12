# Research: sources/linux/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_cmd.h

## Purpose

This header declares the AMDGPU-specific extension of the rascore command protocol. It reserves the AMDGPU command ID range, defines request/response payloads for memory-FD translation, and exposes manager command dispatch helpers.

## Important APIs/Data Structures

- `enum amdgpu_ras_cmd_id` starts at `RAS_CMD_ID_AMDGPU_START` and currently defines `RAS_CMD__TRANSLATE_MEMORY_FD`.
- `struct ras_cmd_translate_memory_fd_req` carries a device handle, memory type, fd, address, and reserved fields.
- `struct ras_cmd_translate_memory_fd_rsp` returns version, start, size, and reserved fields.
- `amdgpu_ras_handle_cmd()` dispatches AMDGPU command IDs or AMDGPU overrides of common command IDs.
- `amdgpu_ras_submit_cmd()` submits a full `struct ras_cmd_ctx` through AMDGPU/VF/rascore routing.

## Control Flow

- Callers build a `ras_cmd_ctx` using rascore's common command envelope and use IDs from this header for AMDGPU-specific extensions.
- `amdgpu_ras_submit_cmd()` decides whether the command is handled locally, by rascore, or through the virtualized RAS path.

## Dependencies

- Includes `ras.h`, which brings in `ras_cmd.h` and the `struct ras_core_context`/`struct ras_cmd_ctx` declarations.
- The memory-FD request/response structures depend on the generic `struct ras_cmd_dev_handle`.

## Integration Points

- Used by `amdgpu_ras_cmd.c`, `amdgpu_ras_mgr.c`, and any AMDGPU command front end that needs to issue RAS manager commands.
- Extends rascore's common command namespace without modifying the common enum range.

## Risks

- Struct layout is part of a command ABI-like interface; changing field order or packing assumptions can break callers.
- The AMDGPU command range must not overlap common, MXGPU, or VF ranges from `ras_cmd.h`.
- The header declares `RAS_CMD__TRANSLATE_MEMORY_FD`, but support depends on a corresponding implementation being wired into the command maps.

## Test/Build Signals

- Build signal: command users compile with the AMDGPU ID definitions and dispatch prototypes.
- Runtime signal: AMDGPU-specific command IDs are recognized by the manager and return coherent response sizes.
- Failure signal: `RAS_CMD__ERROR_UKNOWN_CMD` for an AMDGPU ID indicates missing dispatch-map support.
