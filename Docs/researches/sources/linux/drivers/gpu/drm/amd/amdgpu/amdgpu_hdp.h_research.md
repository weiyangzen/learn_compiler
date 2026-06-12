# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_hdp.h

## Purpose
`amdgpu_hdp.h` declares the common HDP block interface used for host-data-path cache flushing, invalidation, clock-gating hooks, register initialization, and RAS state.

## Important APIs/Data Structures
- `struct amdgpu_hdp_ras` wraps an `amdgpu_ras_block_object`.
- `struct amdgpu_hdp_funcs` provides callbacks for `flush_hdp`, `invalidate_hdp`, clock-gating updates/query, and register initialization.
- `struct amdgpu_hdp` stores the active RAS interface, callback table, and RAS object.
- Public functions include `amdgpu_hdp_ras_sw_init`, `amdgpu_hdp_generic_flush`, `amdgpu_hdp_invalidate`, and `amdgpu_hdp_flush`.

## Control Flow
The header contains declarations only. ASIC code fills `adev->hdp.funcs` and optional RAS state. Common code calls the declared helpers to register RAS and perform flush/invalidate actions through callback dispatch.

## Dependencies
It includes `amdgpu_ras.h` and assumes `struct amdgpu_device` and `struct amdgpu_ring` are visible from includers. It depends conceptually on ring register-write support and ASIC HDP callbacks.

## Integration Points
The HDP interface is used by command submission, memory synchronization, KFD-related flushes, RAS setup, and clock-gating paths. It is a small boundary between common driver code and ASIC-specific HDP register programming.

## Risks
Missing callbacks can result in no flush or invalidate operation. Clock-gating callback semantics are hardware-specific, so implementers must keep flags and register setup consistent with power-management expectations. RAS state is optional and must be null-checked by users.

## Test/Build Signals
Build signals include callback prototype compatibility with ASIC implementations. Runtime signals include visible HDP RAS registration, successful command memory coherency, and clock-gating state reporting when callbacks are present.
