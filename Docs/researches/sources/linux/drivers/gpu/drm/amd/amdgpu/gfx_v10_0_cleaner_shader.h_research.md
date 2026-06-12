# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v10_0_cleaner_shader.h

## Purpose

This header embeds preassembled GFX10 cleaner shader programs as static `u32` arrays. The cleaner shaders are intended to be copied into GPU-accessible memory and launched by AMDGPU firmware/ring logic to scrub GPU execution state, including VGPRs, SGPRs, and LDS, on supported GFX10 ASIC variants.

## Important APIs/Data Structures

- `static const u32 gfx_10_1_10_cleaner_shader_hex[]`: machine-code dword image for the GFX 10.1.10 cleaner shader.
- `static const u32 gfx_10_3_0_cleaner_shader_hex[]`: machine-code dword image for the GFX 10.3.0 cleaner shader.

The arrays are declared `static const`, so each translation unit that includes this header gets an internal-linkage copy. There is no function wrapper, metadata structure, or explicit size macro; users must use `sizeof(array)` or an equivalent compile-time size calculation.

## Control Flow

The C header itself has no control flow. The embedded shader code represents GPU-side control flow:

- The GFX 10.1.10 image begins with barrier/branch logic that appears to conditionally clean VGPRs and LDS based on a user-data SGPR flag, matching the paired assembly file's documented behavior.
- Both images contain loops encoded as branch instructions for clearing vector registers, LDS, scalar registers, VCC, and TTMP registers.
- The GFX 10.3.0 image differs in several encoded operands, reflecting ASIC-specific register or SGPR conventions.

## Dependencies

- Requires `u32` to be defined by the including AMDGPU/Linux headers.
- The arrays are intended to match the assembly sources `gfx_v10_1_10_cleaner_shader.asm` and `gfx_v10_3_0_cleaner_shader.asm`.
- Runtime use depends on AMDGPU cleaner-shader allocation, upload, and packet emission code outside this header.

## Integration Points

- Provides binary payloads for AMDGPU GFX cleaner shader setup.
- Expected integration is through fields such as cleaner shader pointer, size, and GPU address in the AMDGPU GFX state, followed by KIQ/ring commands that point firmware at the uploaded shader.
- The variants allow ASIC/IP-version selection without assembling shader source at kernel build time.

## Risks

- The binary arrays must stay synchronized with the assembly comments and source. A one-dword mismatch can change GPU state-scrubbing semantics and may be hard to diagnose from C code.
- Internal linkage means inclusion from multiple C files duplicates the arrays in object files if used broadly.
- There is no embedded version, checksum, or length assertion tying the hex blobs back to the assembly source.
- Incorrect ASIC selection could run a shader with the wrong SGPR or flat-scratch assumptions.

## Test/Build Signals

- Build validation requires that includers have `u32` available and that array names do not collide inside a translation unit.
- Functional validation should confirm the selected blob uploads to the cleaner shader BO and that the emitted cleaner-shader packet completes on each supported GFX10 target.
- Regression signals include GPU hangs during queue isolation/reset paths, bad firmware status after cleaner shader launch, or stale register/LDS state after isolation tests.
