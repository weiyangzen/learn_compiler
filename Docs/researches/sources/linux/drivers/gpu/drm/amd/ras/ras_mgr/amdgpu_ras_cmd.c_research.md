# Research: sources/linux/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_cmd.c

## Purpose

This file implements AMDGPU-specific RAS command handling on top of rascore's generic command protocol. It validates AMDGPU memory/error-injection constraints, dispatches manager-local commands, routes unknown commands to rascore, and forwards command execution to the virtualized RAS path on SR-IOV VFs.

## Important APIs/Data Structures

- `amdgpu_ras_handle_cmd()` dispatches IDs in `amdgpu_ras_cmd_maps`.
- `amdgpu_ras_submit_cmd()` is the public command transport used by the manager; it fills `cmd->cmd_res` and validates output size.
- `amdgpu_ras_cmd_maps[]` maps `RAS_CMD__INJECT_ERROR`, `RAS_CMD__GET_SAFE_FB_ADDRESS_RANGES`, and `RAS_CMD__TRANSLATE_FB_ADDRESS` to AMDGPU-specific handlers.
- `struct ras_cmd_ctx`, `struct ras_cmd_inject_error_req`, `struct ras_cmd_ras_safe_fb_address_ranges_rsp`, and `struct ras_cmd_translate_fb_address_*` are consumed from `ras_cmd.h`.
- `RAS_UMC_INJECT_ADDR_LIMIT` enforces a 52-bit UMC injection address limit.

## Control Flow

- `amdgpu_ras_submit_cmd()` initializes command response fields, sends VF commands to `amdgpu_virt_ras_handle_cmd()`, denies commands when rascore is disabled, waits up to 60 seconds for GPU reset to finish, and then tries AMDGPU handlers before falling back to `rascore_handle_cmd()`.
- Error injection validates retired-page status, VRAM range, and XGMI global address conversion for UMC, temporarily disables XGMI/DF low-power states for XGMI WAFL injection, calls rascore, and restores power policy when no RAS interrupt fired.
- Safe framebuffer range queries copy AMDGPU memory partition ranges into a RAS command response.
- Framebuffer translation converts between SOC physical and bank addresses by delegating to `ras_cmd_translate_soc_pa_to_bank()` and `ras_cmd_translate_bank_to_soc_pa()`.

## Dependencies

- Depends on AMDGPU device state, GMC VRAM and memory partition metadata, XGMI node information, DPM policy controls, and RAS manager retired-page checks.
- Depends on rascore command handling and address translation helpers.
- Depends on `amdgpu_virt_ras_cmd.c` for SR-IOV VF command routing.

## Integration Points

- Called from `amdgpu_ras_mgr_handle_ras_cmd()` after a `ras_cmd_ctx` is assembled from external input/output buffers.
- Bridges user/admin RAS command IDs to AMDGPU hardware policy and rascore generic operations.
- Integrates with XGMI and DPM power policy code for safe error injection.

## Risks

- Command return semantics are two-layered: `amdgpu_ras_submit_cmd()` often returns transport success while the actual command status is stored in `cmd->cmd_res`.
- Injection mutates `req->address` for XGMI global addressing, so reused input buffers must not assume the local address remains intact.
- Output size checks happen after command execution; callers must size buffers conservatively.
- Waiting for reset uses a fixed 60-second loop and can produce timeout behavior independent of command logic.

## Test/Build Signals

- Build signal: links against rascore command helpers, DPM helpers, and virtualization command handlers.
- Runtime signal: command queries return `RAS_CMD__SUCCESS` transport status with expected `cmd_res` and output sizes.
- Failure signal: access denied on injection, invalid input size/data, or output buffer overflow status indicate validation or caller-buffer issues.
