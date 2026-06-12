# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_vce.h

## Purpose
`amdgpu_vce.h` declares the legacy VCE video encode state and public APIs used by AMDGPU ASIC IP code, command submission, power management, and ring functions.

## Important APIs/Data Structures
- Constants define maximum VCE handles, firmware offset, harvest flags, and a firmware version threshold.
- `struct amdgpu_vce` stores firmware BO state, CPU/GPU addresses, saved image, firmware/fb versions, session handle arrays, file owners, image sizes, idle work/mutex, firmware pointer, rings, IRQ, harvest state, scheduler entity, soft reset state, ring count, key selection, and GART node.
- Public functions cover early/software init/fini, entity init, suspend/resume, handle cleanup, CS parsing, VM-mode parsing, ring IB/fence emission, ring tests, power-use bracketing, emitted-size helpers, and ring priority.

## Control Flow
The declared API supports a firmware-first flow: early init loads firmware, software init allocates VCPU memory, resume writes firmware to the BO, command parsing validates sessions and patches addresses, and idle work gates power after use. File cleanup destroys any sessions still owned by the DRM file.

## Dependencies
The header relies on AMDGPU BO, ring, IRQ, scheduler entity, delayed work, mutex, firmware, DRM file, parser/job/IB, and ring priority types from the AMDGPU and DRM subsystems.

## Integration Points
`adev->vce` embeds this state. ASIC-specific VCE IP blocks call init/fini and ring helper APIs. Command submission uses parser hooks. Power management uses begin/end-use hooks. File teardown uses `amdgpu_vce_free_handles`.

## Risks
The fixed handle table can leak or collide if file ownership is not maintained consistently. `num_rings` and harvest flags must match ASIC setup before ring iteration. Firmware version influences command message layout, so stale or missing firmware can break create/destroy tests.

## Test/Build Signals
Compile signals come from VCE implementation and ring/IP block users. Runtime checks include firmware load, ring test, IB test, parser behavior for create/encode/destroy sequences, handle cleanup, and power-gating after idle.
