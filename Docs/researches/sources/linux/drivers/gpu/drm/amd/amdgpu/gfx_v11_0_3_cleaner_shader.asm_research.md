# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v11_0_3_cleaner_shader.asm

## Purpose

This file is the GFX11 assembler source for a cleaner compute shader. The comments describe it as the first 64 dwords, or 256 bytes, of a 192 dword cleaner shader intended for Navi3-era GFX11 hardware. Its job is to scrub LDS, SGPR, VGPR, VCC, flat scratch, and TTMP state so stale shader state is not left resident after command execution.

The shader is declared as `shader main`, `asic(GFX11)`, `type(CS)`, and `wave_size(32)`. It is not C code and exposes no kernel function; it is the readable source corresponding to a compiled u32 shader blob in the paired header.

## Important APIs/Data Structures

- `shader main`: Declares the compute shader entrypoint for the assembler.
- `S_BARRIER`: Forces all waves in the workgroup to launch before any wave can finish, which the comments say is required to avoid leaving some SGPRs uncleared.
- `v_movreld_b32`: Used in a relative-address loop to clear VGPRs.
- `ds_write2_b64`: Writes zeroed VGPR pairs to LDS in 64-bit chunks.
- `s_movreld_b32`: Used in a relative-address loop to clear SGPRs.
- Special registers touched include `m0`, `exec_lo`, `exec_hi`, `vcc`, `flat_scratch_lo`, `flat_scratch_hi`, and `ttmp0` through `ttmp15`.

## Control Flow

Execution starts with `S_BARRIER` to wait for all waves in the workgroup. The shader then clears VGPRs by loading `m0` with `0x58` and looping over eight relative VGPR writes per iteration until the decrementing `m0` loop terminates.

After VGPR clearing, the shader checks bit 31 of `s0`, described as the first-wave term from the threadgroup size state. Only the first wave performs LDS clearing. That path sets all EXEC lanes active, computes a per-lane LDS byte offset in `v1`, and iterates 64 times, issuing paired 64-bit LDS writes and adding `0x400` to advance through the LDS region.

All waves then reach the SGPR cleanup loop. `m0` is initialized to `0x68`, and the shader repeatedly writes zero to four relative SGPRs per iteration. Finally it explicitly clears `vcc`, flat scratch SGPRs, and TTMP pairs before `s_endpgm`.

## Dependencies

This file depends on the GFX11 assembler syntax and instruction set. It assumes the hardware behavior described in the comments: wave32 execution, a 32-wave-per-CU workgroup, 64 VGPRs per wave, and first-wave tagging in `s0` when `COMPUTE_PGM_RSRC2.tg_size_en` is set.

It has no C-level includes, macros, or direct compile-time dependencies visible in the file. Its practical dependency is that some build or firmware-generation step assembles this source into the u32 array carried by `gfx_v11_0_cleaner_shader.h`.

## Integration Points

The integration point is the cleaner shader mechanism used by the AMDGPU GFX ring code. This source documents the intended behavior of the compiled shader blob for `gfx_11_0_3`; the paired header contains `gfx_11_0_3_cleaner_shader_hex[]`, which is the artifact a C driver can embed or upload.

The GFX12 code in this work item has a `PACKET3_RUN_CLEANER_SHADER` emitter, but this assembler file itself targets GFX11 and does not directly reference the GFX12 implementation.

## Risks

- The comments and loop constants are hardware-specific. Changing wave size, workgroup shape, first-wave metadata, or VGPR/SGPR allocation assumptions can make the scrub incomplete.
- The LDS clearing path depends on `s0` bit 31 correctly identifying the first wave. If launch setup differs, either no wave or too many waves could clear LDS.
- Relative SGPR/VGPR writes depend on `m0`; modifying `m0` setup or loop counts can leave registers uncleared or write outside the intended range.
- The file comments contain typos and mention "compilation" toggling between `main` and `main_1`, so maintainers should verify the source-to-binary generation process before editing.

## Test/Build Signals

There is no in-file unit test or build target. Useful validation signals are assembler success for `asic(GFX11)` compute syntax, exact binary match against the embedded `gfx_11_0_3_cleaner_shader_hex[]` blob, and runtime evidence that `PACKET3_RUN_CLEANER_SHADER` completes without hangs on supported GFX11 hardware.

Functional testing should stress context switches, preemption, reset, and isolation paths where stale LDS/SGPR/VGPR contents would be observable. The shader itself ends with `s_endpgm`; hangs, command processor timeouts, or incomplete ring tests after cleaner shader emission would be direct failure signals.
