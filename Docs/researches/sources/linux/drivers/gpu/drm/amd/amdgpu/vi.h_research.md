# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/vi.h

## Purpose

This header exposes the small public interface for the AMDGPU VI common layer implemented in `vi.c`. It lets other AMDGPU code select instanced SRBM registers, install VI virtualization operations, register VI IP blocks, and initialize legacy doorbell indices.

## Important APIs/Data Structures

- `VI_FLUSH_GPU_TLB_NUM_WREG` defines the number of write-register operations used by the VI TLB flush path.
- `vi_srbm_select(struct amdgpu_device *adev, u32 me, u32 pipe, u32 queue, u32 vmid)` selects register instances by micro-engine, pipe, queue, and VMID.
- `vi_set_virt_ops(struct amdgpu_device *adev)` installs VI SR-IOV virtualization callbacks.
- `vi_set_ip_blocks(struct amdgpu_device *adev)` builds the chip-specific AMDGPU IP block list for VI-family devices.
- `legacy_doorbell_index_init(struct amdgpu_device *adev)` assigns legacy doorbell indices for KIQ, MEC, GFX, SDMA, and IH users.

## Control Flow

- Generic AMDGPU family setup includes this header and calls `vi_set_ip_blocks()` after ASIC identification to populate the device's IP block array.
- Virtualization setup calls `vi_set_virt_ops()` when the VI SR-IOV operations table is needed.
- GFX or queue-management paths call `vi_srbm_select()` around indexed register accesses and should restore broad selection after narrow access.
- Doorbell setup calls `legacy_doorbell_index_init()` through the `init_doorbell_index` callback in `vi_asic_funcs`.

## Dependencies

- The declarations require `struct amdgpu_device` and integer types from AMDGPU/kernel headers included by the translation unit that includes `vi.h`.
- Implementations live in `vi.c` and depend on VI register definitions plus AMDGPU core device infrastructure.

## Integration Points

- This is the boundary between family-neutral AMDGPU initialization code and VI-specific implementation details.
- `vi_srbm_select()` is shared with GFX code that needs per-SE/SH/queue register selection semantics.
- `legacy_doorbell_index_init()` connects VI-era doorbell numbering with common ring and interrupt setup code.

## Risks

- The header does not include `amdgpu.h`, so include ordering must provide `struct amdgpu_device` and `u32` definitions.
- Callers of `vi_srbm_select()` must handle serialization and restore selection state where required; the prototype alone does not enforce that contract.
- `VI_FLUSH_GPU_TLB_NUM_WREG` is a hardware contract. Changing it without auditing the TLB flush emitter can break VM invalidation.

## Test/Build Signals

- Build signal: users of this header should compile without implicit type or prototype warnings when included in AMDGPU source files.
- Runtime signal: successful VI ASIC probe, queue initialization, and VM/TLB operations indicate the exported declarations are bound to the expected implementations.
