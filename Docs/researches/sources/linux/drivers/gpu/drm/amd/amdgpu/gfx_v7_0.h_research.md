# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v7_0.h

## Purpose

`gfx_v7_0.h` is the public header for the GFX7 AMDGPU implementation in `gfx_v7_0.c`. It exposes the GFX7 IP block descriptors and the MQD commit helper needed outside the implementation file while keeping the detailed register programming and lifecycle code private to the `.c` file.

## Important APIs and Data Structures

- `gfx_v7_1_ip_block`, `gfx_v7_2_ip_block`, and `gfx_v7_3_ip_block` are declared as external `const struct amdgpu_ip_block_version` objects. They identify the GFX IP block type and version metadata for GFX7 minor revisions and point to the shared GFX7 function table in the implementation.
- `struct amdgpu_device` is forward-declared so the header can declare functions that accept a device pointer without including the full AMDGPU device definition.
- `struct cik_mqd` is forward-declared for the same reason; the MQD layout is needed by the implementation and by callers that pass MQD objects, but not by this header itself.
- `int gfx_v7_0_mqd_commit(struct amdgpu_device *adev, struct cik_mqd *mqd);` is the exported function declaration for committing a CIK MQD to hardware.
- The include guard `__GFX_V7_0_H__` prevents duplicate declarations.

## Control Flow

This header has no runtime control flow. Its role is compile-time interface exposure. A compilation unit that includes this header can reference the GFX7 IP block descriptors during ASIC/IP discovery and can call `gfx_v7_0_mqd_commit()` when it already has an `amdgpu_device` and a prepared `cik_mqd`.

The corresponding implementation defines the declared IP block descriptors at the end of `gfx_v7_0.c`. The MQD commit function is implemented in the compute queue setup area of that file and assumes queue selection has already been performed before it writes HQD/MQD registers.

## Dependencies

- The header depends on the existence of `struct amdgpu_ip_block_version`, but it does not define or include it directly. Callers normally include this header from contexts where AMDGPU IP block definitions are already available.
- The function declaration depends on `struct amdgpu_device` and `struct cik_mqd`; both are forward declarations here to keep the header lightweight.
- The implementation-side semantics depend on CIK/GFX7 register layout and `struct cik_mqd` field ordering, but those details are intentionally not exposed here.

## Integration Points

- ASIC registration or discovery code can use the three IP block descriptor declarations to attach the GFX7 block implementation for GFX 7.1, 7.2, or 7.3 hardware.
- Compute queue or KFD-adjacent code that prepares a CIK MQD can use `gfx_v7_0_mqd_commit()` to program the currently selected hardware queue.
- The header is the boundary between generic AMDGPU/GFX7 integration and the implementation file's private helpers. Most GFX7 helpers are static in `gfx_v7_0.c` and cannot be called through this header.

## Risks

- Because `struct amdgpu_ip_block_version` is not forward-declared in this header, any file including this header must already have a visible declaration for that type or include ordering will matter.
- `gfx_v7_0_mqd_commit()` exposes a low-level hardware programming operation. The declaration alone does not communicate that the caller must select the correct MEC/pipe/queue context before calling it.
- The function takes a mutable `struct cik_mqd *` and a broad `struct amdgpu_device *`; misuse can program incorrect HQD registers or commit stale MQD contents.
- Adding declarations here expands cross-file coupling. Most helper functions should remain private in `gfx_v7_0.c` unless there is a concrete external caller.

## Test and Build Signals

- Header build coverage is provided by compiling any object that includes `gfx_v7_0.h` together with the AMDGPU definitions for `struct amdgpu_ip_block_version`.
- Link coverage requires the three declared IP block descriptors and `gfx_v7_0_mqd_commit()` to be defined exactly once by `gfx_v7_0.c`.
- A compile failure around incomplete `struct amdgpu_ip_block_version` indicates include-order or missing-include issues in a caller.
- Runtime validation of the declared MQD API is indirect: successful compute queue initialization and ring tests in the implementation indicate that committed MQDs were accepted by hardware.
