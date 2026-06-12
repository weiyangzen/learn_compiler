# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v8_0.h

## Purpose

This header is the small public contract for the AMDGPU GFX 8.x implementation. It exposes the GFX 8.0 and GFX 8.1 IP block descriptors and the MQD commit helper implemented in `gfx_v8_0.c`, while hiding the large hardware programming implementation behind forward declarations.

## Important APIs/Data Structures

- `gfx_v8_0_ip_block` is declared as an external `struct amdgpu_ip_block_version` for GFX IP version 8.0.
- `gfx_v8_1_ip_block` is declared as an external `struct amdgpu_ip_block_version` for GFX IP version 8.1.
- `struct amdgpu_device` is forward-declared so callers can pass device state to the MQD commit function without this header including the full AMDGPU device definition.
- `struct vi_mqd` is forward-declared as the VI queue descriptor type programmed by the implementation.
- `int gfx_v8_0_mqd_commit(struct amdgpu_device *adev, struct vi_mqd *mqd);` exposes the low-level operation that writes a prepared VI MQD/HQD register image into hardware for the currently selected queue.

## Control Flow

The header has no executable control flow. Its role is to let other compilation units reference the GFX8 IP block descriptors during AMDGPU IP setup and call `gfx_v8_0_mqd_commit()` after a caller has selected the target MEC/pipe/queue and prepared a `struct vi_mqd`.

The implementation-side control flow is intentionally outside the header: IP lifecycle callbacks, ring initialization, firmware loading, RLC setup, and interrupt handling are all reached through the exported IP block descriptors rather than through separate header declarations.

## Dependencies

- The header depends only on C declarations, an include guard, and the names of `struct amdgpu_ip_block_version`, `struct amdgpu_device`, and `struct vi_mqd`.
- It does not include `amdgpu.h` or `vi_structs.h`; that keeps include weight low but means users must include the full definitions elsewhere when they dereference these types.
- The license block matches the implementation file and permits reuse under the same terms.

## Integration Points

- AMDGPU IP registration code can use `gfx_v8_0_ip_block` or `gfx_v8_1_ip_block` to install the GFX8 lifecycle function table implemented in the C file.
- Queue setup code can call `gfx_v8_0_mqd_commit()` after configuring SRBM queue selection and preparing a `struct vi_mqd` image.
- The header is tightly paired with `gfx_v8_0.c`; every exported symbol declared here is defined there.

## Risks

- `gfx_v8_0_mqd_commit()` is low-level and assumes the caller has selected the correct hardware queue context before calling it. The header cannot express that register-selection precondition.
- Because `struct vi_mqd` is only forward-declared, type layout validation happens in the compilation unit that includes the full VI MQD definition, not in this header.
- The two IP block descriptors share the same implementation function table in the C file. Any behavioral divergence between GFX 8.0 and 8.1 must be handled inside implementation logic rather than through separate header-level APIs.
- Adding more declarations here would increase coupling to the GFX8 implementation. The current narrow surface keeps most hardware details private.

## Test/Build Signals

- Build signal: any file including this header must already have visibility of `struct amdgpu_ip_block_version` before using the extern descriptor objects.
- Link signal: successful linking verifies that `gfx_v8_0.c` provides `gfx_v8_0_ip_block`, `gfx_v8_1_ip_block`, and `gfx_v8_0_mqd_commit()`.
- Runtime signal: successful GFX8 IP registration and compute queue bring-up indirectly validate the descriptor declarations and the MQD commit entry point.
