# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_rlc.c

## Purpose
This file implements common RunList Controller support for AMDGPU graphics: entering/exiting safe mode, allocating save/restore, clear-state, and CP table buffers, freeing those buffers, and parsing RLC firmware metadata from header versions 2.0 through selected 2.x minors.

## Important APIs/Data Structures
Exported APIs include `amdgpu_gfx_rlc_enter_safe_mode`, `amdgpu_gfx_rlc_exit_safe_mode`, `amdgpu_gfx_rlc_init_sr`, `amdgpu_gfx_rlc_init_csb`, `amdgpu_gfx_rlc_init_cpt`, `amdgpu_gfx_rlc_setup_cp_table`, `amdgpu_gfx_rlc_fini`, and `amdgpu_gfx_rlc_init_microcode`. The code fills fields in `adev->gfx.rlc`, including firmware versions, offsets, restore lists, ucode pointers, and PSP firmware table entries.

## Control Flow
Safe-mode entry/exit first checks cached state, verifies RLC is enabled, and only toggles hardware when relevant graphics clock-gating flags are set. Save/restore initialization allocates a reserved BO and copies the register list. Clear-state initialization allocates a kernel BO sized by the RLC function table. CP table initialization allocates a reserved BO and fills it from CE/PFP/ME/MEC firmware jump tables. Microcode initialization rejects major versions below 2, always parses v2.0 common data, then conditionally parses v2.1, v2.2, and exactly one of v2.3, v2.4, or v2.5 minor-specific sections.

## Dependencies
The file depends on AMDGPU core, GFX firmware headers, RLC function callbacks, BO allocation helpers, endian conversion helpers, PSP firmware loading state, and firmware blobs already loaded into `adev->gfx.*_fw`.

## Integration Points
Graphics IP initialization uses these helpers before hardware start. PSP firmware loading consumes the `adev->firmware.ucode` entries and aggregate `fw_size` populated here. Power-gating and clock-gating programming use safe mode around sensitive changes. CP firmware jump table data is staged for RLC consumption.

## Risks
Firmware parsing trusts offsets and sizes from firmware headers. `amdgpu_gfx_rlc_setup_cp_table` relies on `max_me` and firmware availability matching expected engines. The v2.3/v2.4/v2.5 parsing uses equality rather than `>=`, so newer minor versions need explicit support. Safe-mode indexing assumes `xcc_id` is within `AMDGPU_MAX_RLC_INSTANCES`.

## Test/Build Signals
Build signals include matching firmware header structures and RLC function-table fields. Runtime signals include successful BO allocation, populated RLC firmware versions, PSP `fw_size` growth for relevant ucode IDs, and safe-mode toggles during graphics clock/power-gating transitions.
