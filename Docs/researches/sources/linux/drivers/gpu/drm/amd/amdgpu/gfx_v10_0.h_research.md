# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v10_0.h

## Purpose

This header is the public declaration point for the GFX 10.0 AMDGPU IP block. It exposes the `gfx_v10_0_ip_block` descriptor so the broader AMDGPU IP discovery and initialization code can register and drive the GFX10 hardware block through the standard `amdgpu_ip_block_version` interface.

## Important APIs/Data Structures

- `extern const struct amdgpu_ip_block_version gfx_v10_0_ip_block`: the single exported symbol. The structure type implies a hardware IP descriptor with version metadata and function callbacks, although the implementation is outside this listed file.
- `__GFX_V10_0_H__`: include guard preventing duplicate declarations.

No functions, inline helpers, register definitions, or local data structures are defined here.

## Control Flow

There is no runtime control flow. Compile-time flow is limited to the include guard and the external declaration. Any module including this header can refer to `gfx_v10_0_ip_block`, but initialization behavior is controlled by the definition of that symbol elsewhere.

## Dependencies

The header assumes `struct amdgpu_ip_block_version` is visible to the includer before or through the surrounding AMDGPU include graph. It does not include `amdgpu.h` itself, so it relies on inclusion order used by the AMDGPU driver sources.

## Integration Points

- Integrates GFX10 with the AMDGPU IP-block registration model through `gfx_v10_0_ip_block`.
- The symbol is expected to be consumed by GPU family discovery code that selects IP blocks by ASIC/IP version.
- Because this file carries only the declaration, ABI/API stability depends on the symbol name and the shape of `struct amdgpu_ip_block_version` supplied by the core AMDGPU headers.

## Risks

- A missing or renamed implementation of `gfx_v10_0_ip_block` would produce a link failure for users of this header.
- Since the header does not include the struct definition, including it without prior AMDGPU type declarations can cause compile errors in standalone or reordered builds.
- The copyright line says "dvanced Micro Devices"; this is textual and not behavior-affecting, but it is a noticeable source hygiene issue.

## Test/Build Signals

- Kernel build should compile all translation units including this header without an unknown type error for `struct amdgpu_ip_block_version`.
- Link should resolve `gfx_v10_0_ip_block`.
- There are no unit-level runtime tests for this header; validation comes from successful AMDGPU GFX10 IP registration and probe paths in an integrated build.
