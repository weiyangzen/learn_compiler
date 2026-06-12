# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/vpe_v6_1.h

## Purpose

This header exposes the VPE 6.1 setup entry point to the rest of AMDGPU. It is the narrow declaration layer for installing VPE 6.1 callbacks into `struct amdgpu_vpe`.

## Important APIs/Data Structures

- `vpe_v6_1_set_funcs(struct amdgpu_vpe *vpe)` assigns generation-specific VPE operation and trap IRQ function tables.
- The header includes `amdgpu_vpe.h`, which provides the `struct amdgpu_vpe` type and common VPE interfaces used by the implementation.

## Control Flow

- During VPE IP initialization, common AMDGPU code calls `vpe_v6_1_set_funcs()` after allocating or locating the device's `amdgpu_vpe` structure.
- After this assignment, subsequent common VPE operations dispatch through the function tables implemented in `vpe_v6_1.c`.

## Dependencies

- Depends on `amdgpu_vpe.h` for type definitions.
- The implementation depends on VPE 6.1 register headers, firmware helpers, ring helpers, and IRQ infrastructure, but this header intentionally hides those details.

## Integration Points

- This is the compile-time boundary between common VPE code and the VPE 6.1 hardware-specific implementation.
- The exported function is used wherever IP-version dispatch selects VPE 6.1 behavior.

## Risks

- Calling `vpe_v6_1_set_funcs()` on a non-6.1 VPE instance would install callbacks with the wrong register layout.
- The header does not validate the `vpe` pointer or device IP version; callers must perform selection before calling it.

## Test/Build Signals

- Build signal: source files selecting VPE 6.1 should resolve this prototype and link against `vpe_v6_1.c`.
- Runtime signal: successful VPE firmware loading, ring startup, and trap IRQ processing indicate this setup function installed the expected callbacks.
