# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v11_0_cleaner_shader.h

## Purpose

This header embeds the compiled cleaner shader for `gfx_11_0_3` as a static u32 array. It provides C code with a directly linkable shader binary rather than requiring the assembler source at runtime.

The blob corresponds to the GFX11 cleaner shader source in `gfx_v11_0_3_cleaner_shader.asm`, whose comments describe clearing LDS, SGPRs, VGPRs, VCC, flat scratch, and TTMP state.

## Important APIs/Data Structures

- `static const u32 gfx_11_0_3_cleaner_shader_hex[]`: The only defined symbol. It is file-local because it is `static`, constant because the shader words should not be mutated, and typed as 32-bit dwords matching packet/upload expectations.

The array contains the machine-code dwords for the cleaner shader. There are no function declarations, struct definitions, include guards, or helper macros in this file.

## Control Flow

There is no executable C control flow. The intended control flow is encoded in the dword array. Based on the paired assembler source, that encoded program begins with a barrier, clears VGPRs in a loop, conditionally clears LDS from the first workgroup wave, clears SGPRs in a loop, clears special scalar state, and terminates.

Any driver path using this file would consume the array as data, most likely by copying it to a firmware or GPU-visible buffer or by referencing it from a cleaner-shader setup path.

## Dependencies

The file depends on `u32` being defined before inclusion. It does not include a kernel integer header itself, so it must be included only after the surrounding AMDGPU/Linux headers have introduced `u32`.

Its semantic dependency is the GFX11 cleaner shader ISA contract. The array is useful only for hardware and driver paths that understand this exact compiled shader format.

## Integration Points

The symbol name identifies the blob as the `gfx_11_0_3` cleaner shader. It is expected to integrate with AMDGPU GFX code that selects cleaner shader binaries by IP version or ASIC family and with command submission paths that can run a cleaner shader.

The header has no direct reference to `gfx_v12_0.c`; the integration is conceptual through the common cleaner-shader feature, not by a visible include in the GFX12 source in this work item.

## Risks

- Because the blob is raw machine code, reviewers cannot verify behavior from this header alone; it must stay synchronized with the assembler source.
- The absence of an include guard is acceptable for a private static blob only if it is included in a controlled way. Multiple inclusion in one translation unit would redefine the same `static const` array.
- The header assumes `u32` is already defined, which can produce build failures if the include order changes.
- A single incorrect dword can alter privileged GPU state-clearing behavior and may show up only as hardware hangs, security isolation failures, or sporadic context corruption.

## Test/Build Signals

The primary build signal is successful compilation of any translation unit that includes the header with `u32` in scope and without duplicate inclusion. A stronger validation signal is a reproducible assembler-to-hex comparison against `gfx_v11_0_3_cleaner_shader.asm`.

Runtime signals include cleaner shader packet success, ring progress after shader execution, reset/preemption stability, and absence of stale register or LDS data in isolation-oriented tests.
