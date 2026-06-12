# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_0_cleaner_shader.h

## Purpose

This header embeds cleaner shader machine-code words for GFX 9-class hardware. It currently has an empty placeholder array for `gfx_9_0_cleaner_shader_hex` and a populated `gfx_9_4_2_cleaner_shader_hex` array that represents a compiled shader intended to clear LDS, SGPR, VGPR, VCC, flat scratch, and TTMP state.

## Important APIs/Data Structures

- `static const u32 __maybe_unused gfx_9_0_cleaner_shader_hex[]`: placeholder for a GFX 9.0 cleaner shader. The `__maybe_unused` annotation suppresses unused warnings when the empty placeholder is included.
- `static const u32 gfx_9_4_2_cleaner_shader_hex[]`: compiled dword stream for the GFX 9.4.2 cleaner shader.
- The arrays are `static`, so each including translation unit gets its own internal-copy symbol rather than linking to a shared object.

## Control Flow

The file contains data only. Control flow is encoded in the shader dwords, not in C. The GFX 9.4.2 stream includes branches and loops corresponding to a shader that conditionally clears VGPR/LDS and then clears SGPR-like state before ending the program.

## Dependencies

The header requires `u32` and `__maybe_unused` definitions from kernel/AMDGPU include context. It has no explicit include guard, so it is meant to be included where a local shader array definition is acceptable.

## Integration Points

- A consumer can pass `gfx_9_4_2_cleaner_shader_hex` to compute dispatch or firmware-loading paths that require an embedded cleaner shader binary.
- The dword stream corresponds conceptually to `gfx_v9_4_2_cleaner_shader.asm`, which provides the readable assembly source for the same cleaner behavior.
- The placeholder `gfx_9_0_cleaner_shader_hex` indicates an expected but not yet populated GFX 9.0 variant.

## Risks

- The header has no include guard and defines `static` arrays; multiple includes in one translation unit would cause duplicate definition errors.
- The GFX 9.0 array is empty. Any code assuming it contains runnable shader code would dispatch invalid or no work.
- The binary shader is opaque to C-level review. Any mismatch between the dword stream, assembly source, register ABI, or hardware generation can produce silent register-cleaning failures.
- Because this is a header-defined binary blob, changes can affect every translation unit that includes it.

## Test/Build Signals

- Build signals are successful compilation of any consumer with valid `u32` and `__maybe_unused` definitions.
- A size check on `gfx_9_4_2_cleaner_shader_hex` can detect accidental truncation.
- Runtime signals would be successful cleaner dispatch completion and post-dispatch absence of stale LDS/SGPR/VGPR state on supported GFX 9.4.2 hardware.
