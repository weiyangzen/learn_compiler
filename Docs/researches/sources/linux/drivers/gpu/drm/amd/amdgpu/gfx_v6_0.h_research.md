# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v6_0.h

## Purpose

`gfx_v6_0.h` is the public header for the AMDGPU GFX 6.0 IP block implementation. Its only functional role is to declare the `gfx_v6_0_ip_block` descriptor so other AMDGPU source files can register or reference the GFX6 block without including the implementation file.

## Important APIs and data structures

- The include guard is `__GFX_V6_0_H__`.
- The sole API is `extern const struct amdgpu_ip_block_version gfx_v6_0_ip_block;`.
- The declared object is defined in `gfx_v6_0.c` as a GFX IP block with version `6.0.0` and a callback table for lifecycle, idle, clockgating, and powergating operations.
- The header does not define structs, enums, inline helpers, register constants, or firmware names.

## Control flow

This header has no executable control flow. At compile time, including it makes the external `gfx_v6_0_ip_block` symbol visible to translation units that assemble AMDGPU IP block lists or dispatch hardware-specific setup.

At runtime, control flow enters the GFX6 implementation only after some other code uses the declared `gfx_v6_0_ip_block` object and the AMDGPU IP-block framework invokes its callback table.

## Dependencies

The declaration relies on `struct amdgpu_ip_block_version` being known by the including translation unit or by prior included AMDGPU headers. This header does not include `amdgpu.h` itself, so include order matters for standalone use.

The implementation-side dependency is `gfx_v6_0.c`, which provides the symbol and all callback functions referenced by the IP block descriptor.

## Integration points

The header is the narrow integration boundary between the GFX6 implementation and the rest of the driver. Consumers should include this header when they need the `gfx_v6_0_ip_block` descriptor for device/IP discovery tables.

Because it exposes only the IP-block descriptor, all lower-level details stay private to `gfx_v6_0.c`: firmware loading, ring functions, IRQ handlers, RLC helpers, packet emission, and hardware register programming.

## Risks

The header assumes external consumers already have a declaration for `struct amdgpu_ip_block_version`. Including this file before the relevant AMDGPU core declarations would produce a compile error.

The symbol declaration and implementation must remain synchronized. Renaming, changing constness, or changing the IP-block descriptor type in `gfx_v6_0.c` without updating this header would break consumers at compile or link time.

Since the header exposes no feature flags or helper wrappers, any consumer needing finer-grained GFX6 behavior must depend on other AMDGPU abstractions rather than this header.

## Test/build signals

The primary build signal is successful compilation and linking of consumers that reference `gfx_v6_0_ip_block`. A missing definition would surface as a link error; a missing prior struct declaration would surface as a compile error.

There are no direct unit-testable behaviors in this header. Runtime validation is indirect: if AMDGPU selects the GFX6 IP block and the callbacks in `gfx_v6_0.c` initialize successfully, this header has served its integration purpose.
