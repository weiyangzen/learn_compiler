# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v12_1.c

## Purpose
This file implements GFXHUB VM/GART programming for GC 12.1 hardware with multi-XCC awareness and XCP callbacks. It extends the v12-style GFXHUB model across selected XCC masks, programs 64-bit aperture register pairs, handles per-XCC VM hub metadata, and supports partition suspend/resume for selected instances.

## Important APIs and Data Structures
- `gfxhub_v12_1_funcs` exports the generic `amdgpu_gfxhub_funcs` callbacks.
- `gfxhub_v12_1_xcp_funcs` exports per-XCP suspend/resume callbacks.
- `gfxhub_v12_1_vmhub_funcs` provides fault-status printing and invalidate request construction.
- `gfxhub_v12_1_client_ids[]` maps v12.1 UTCL2 client IDs.
- Per-XCC helpers accept `xcc_mask` and operate on `adev->vmhub[AMDGPU_GFXHUB(i)]`.

## Control Flow
`gfxhub_v12_1_init` builds an all-present XCC mask and initializes each VM hub instance. GART enable computes the mask, optionally programs VF FB-location copy registers, programs VMID0 page-table registers, system/AGP/FB apertures, TLB and L2 cache controls, system-domain context, identity aperture disablement, VMID context ranges, and invalidate ranges for each selected XCC. Disable clears contexts, disables L1 TLB, and disables L2 cache where accessible. Fault default setup iterates selected XCCs and writes LO32/HI32 protection fault controls. XCP resume sets fault defaults and re-enables GART for the selected mask; XCP suspend disables GART for the selected mask.

## Dependencies
The file depends on AMDGPU device/GMC/VM manager state, `amdgpu_xcp.h`, GC 12.1.0 offset/mask headers, SOC v1 enum values, SOC15 register helpers, SR-IOV helpers, and `for_each_inst`/`GET_INST` instance mapping. It assumes XCC topology is represented by `adev->gfx.xcc_mask`.

## Integration Points
The generic GFXHUB callbacks are used by memory-management paths for full-device setup. The XCP callbacks allow partial-instance resume/suspend. VM hub metadata feeds generic VM invalidation and fault paths. The fault printer integrates with common VM fault diagnostics, but currently reports only the LO32 status word.

## Risks
This file has explicit TODOs around SR-IOV register access policy and 64-bit L2 protection fault status handling. Fault status HI32 fields are not fully represented by the current print callback. Multi-XCC register programming increases risk of wrong mask selection, wrong logical-to-physical instance mapping, or partial programming during partition transitions. Some constants differ from earlier versions, such as wider identity aperture and invalidation range high values.

## Test and Build Signals
Build success verifies GC 12.1 register names and XCP callback types. Runtime signals include successful GART enable across all XCCs, correct behavior when only an XCP instance mask resumes/suspends, working VM invalidation through each VM hub, sane VM fault logs, and no context/TLB/cache programming failures in SR-IOV and non-SR-IOV modes.
