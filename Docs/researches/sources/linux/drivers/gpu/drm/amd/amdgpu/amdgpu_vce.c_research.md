# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_vce.c

## Purpose
`amdgpu_vce.c` implements legacy VCE video encode support. It handles firmware discovery, VCPU BO allocation, scheduler entity setup, suspend/resume constraints, session handle ownership, VCE command stream validation and relocation, idle power management, ring command emission, and ring/IB tests.

## Important APIs/Data Structures
- `amdgpu_vce_firmware_name` maps ASIC type to firmware file.
- `amdgpu_vce_early_init` loads firmware and decodes version fields.
- `amdgpu_vce_sw_init/sw_fini` allocate/free the VCPU BO, reset handle tables, initialize idle work/mutex, and tear down rings.
- `amdgpu_vce_validate_handle` assigns per-file encode session slots.
- `amdgpu_vce_validate_bo` and `amdgpu_vce_cs_reloc` validate BO mappings and patch IB addresses.
- `amdgpu_vce_ring_parse_cs` parses legacy IBs with full relocation and session tracking.
- `amdgpu_vce_ring_parse_cs_vm` performs handle/session validation for VM mode.
- `amdgpu_vce_ring_emit_ib`, `amdgpu_vce_ring_emit_fence`, `amdgpu_vce_ring_test_ring`, and `amdgpu_vce_ring_test_ib` provide ring integration and diagnostics.

## Control Flow
Early init loads firmware if the ASIC supports VCE. Software init allocates the firmware BO and clears handle slots. Resume copies firmware into the VCPU BO. Command parsing first validates buffer placement and boundary constraints, then walks commands again to enforce session lifecycle, calculate image size, patch relocations, and handle create/destroy bookkeeping. On file close, remaining handles are destroyed by submitting kernel destroy messages. Idle work powers down VCE after all ring fences drain.

## Dependencies
The file depends on AMDGPU firmware helpers, BO/TTM validation, CS mapping lookup, rings/jobs/IBs/fences, DRM scheduler entities, PM/DPM, power/clock gating, DRM file ownership, and VCE packet command constants from AMDGPU core headers.

## Integration Points
The implementation backs `adev->vce` state from `amdgpu_vce.h`, plugs into command submission through parse hooks, uses ring funcs for IB and fence emission, cleans sessions during DRM file teardown, and participates in device suspend/resume and idle power management.

## Risks
Session handle ownership is shared across parser passes; parser error cleanup must clear only newly allocated slots, while successful destroy must clear destroyed slots. BO validation must prevent 4 GB boundary crossings and too-small buffers. Suspend explicitly fails when encode sessions are active. Ring tests skip some rings due to reliability, so test coverage may not exercise all configured VCE rings.

## Test/Build Signals
Build coverage checks firmware constants, VCE command constants, and ring function signatures. Runtime signals include firmware version logging, successful VCE ring0 IB test, parser rejection of invalid command lengths or session ordering, file-close cleanup messages, and correct idle work power-down behavior.
