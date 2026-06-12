# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v12_0.h

## Purpose

This header is the public declaration surface for the GFX 12.0 AMDGPU IP block implementation. It allows other compilation units to reference the GFX12 IP block descriptor and the GFX index mutex helper implemented elsewhere in the same driver area.

## Important APIs/Data Structures

- `extern const struct amdgpu_ip_block_version gfx_v12_0_ip_block`: Declares the IP block descriptor defined in `gfx_v12_0.c`.
- `int gfx_v12_0_request_gfx_index_mutex(struct amdgpu_device *adev, bool req)`: Declares a helper for requesting or releasing a GFX index mutex. The implementation is not present in `gfx_v12_0.c` within this work item, so only its signature is visible here.
- Include guard `__GFX_V12_0_H__`: Prevents repeated declarations within one translation unit.

The header does not define structs of its own; it relies on the caller having declarations for `struct amdgpu_ip_block_version`, `struct amdgpu_device`, and `bool`.

## Control Flow

There is no runtime control flow in this header. It participates in compile-time linkage by declaring symbols used by other AMDGPU source files.

The IP block declaration points consumers toward the lifecycle callbacks in the `gfx_v12_0.c` definition. The mutex helper signature implies a boolean request/release control flow controlled by `req`, but behavior is not visible in this file.

## Dependencies

The file has no includes of its own. It depends on prior includes to define `bool`, `struct amdgpu_device`, and `struct amdgpu_ip_block_version`.

It is paired with `gfx_v12_0.c`, which includes this header after other AMDGPU and kernel headers have supplied those declarations.

## Integration Points

The primary integration point is AMDGPU IP discovery/registration code that needs `gfx_v12_0_ip_block`. Other driver code can include this header to refer to the GFX12 block without directly depending on the implementation file.

The declared mutex helper is an integration point for code that needs coordinated access to GFX index selection state, though the implementation is outside the listed source files.

## Risks

- The copyright header contains a typo: `dvanced Micro Devices, Inc.` rather than `Advanced Micro Devices, Inc.`.
- Because the header does not include prerequisite type declarations, it is include-order sensitive.
- `gfx_v12_0_request_gfx_index_mutex()` is declared but not defined in the listed `gfx_v12_0.c`; if no other source file defines it, linking would fail. Within this subset, that definition cannot be verified.
- Any signature drift between this declaration and its implementation would be a build or ABI maintenance risk.

## Test/Build Signals

Successful compilation of translation units including this header confirms the include guard and prerequisite type visibility. Successful linking confirms that `gfx_v12_0_ip_block` and `gfx_v12_0_request_gfx_index_mutex()` are both defined exactly once somewhere in the driver build.

For this subset, `gfx_v12_0.c` provides the `gfx_v12_0_ip_block` definition, but the mutex helper definition must be validated outside the listed files.
