# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_4_3_cleaner_shader.h

## Purpose
This header embeds the GFX 9.4.3 cleaner shader as a static dword array. It is the C-consumable binary form of the assembly program that clears GPU execution state before or between isolated compute use.

## Important APIs and Data Structures
- `static const u32 gfx_9_4_3_cleaner_shader_hex[]` is the only data object.
- The array contains encoded GPU ISA dwords corresponding to the cleaner shader source.
- The object has internal linkage because it is a `static const` header definition intended for inclusion by one implementation file.

## Control Flow
There is no C control flow. At runtime, `gfx_v9_4_3.c` points `adev->gfx.cleaner_shader_ptr` at this array, records its byte size, initializes GPU memory for it, and emits the cleaner shader packet when the ring callback is used.

## Dependencies
The header depends on `u32` being defined by the including C context. Its contents depend on the instruction encoding generated from `gfx_v9_4_3_cleaner_shader.asm` and on hardware/firmware support for the cleaner shader packet and launch convention.

## Integration Points
The array is included by `gfx_v9_4_3.c` and selected for GC 9.4.3/9.4.4 when MEC firmware version support is sufficient. It integrates with generic AMDGPU cleaner shader allocation and upload helpers through the `adev->gfx.cleaner_shader_*` fields.

## Risks
Because this is raw machine code, source/binary drift is hard to detect during normal C review. A wrong array length, stale encoding, or mismatch with CP launch parameters can cause hangs or incomplete state clearing. Since it is a header-level `static` object, accidental inclusion by multiple large C files would duplicate the blob.

## Test and Build Signals
Compilation verifies only that `u32` is visible and the initializer is syntactically valid. Runtime signals include successful cleaner shader software initialization, GPU upload, and successful completion of rings that emit `PACKET3_RUN_CLEANER_SHADER`.
