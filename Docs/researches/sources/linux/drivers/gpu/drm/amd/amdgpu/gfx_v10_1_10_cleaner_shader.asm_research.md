# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v10_1_10_cleaner_shader.asm

## Purpose

This file is the assembly source for the GFX10.1.10 cleaner shader. The shader is a compute program designed to clear LDS, SGPRs, VGPRs, VCC, and TTMP registers by occupying all wave slots on a CU and scrubbing per-wave and per-workgroup state before termination.

## Important APIs/Data Structures

- `shader main`: declares the shader entry point.
- `asic(GFX10.1)`, `type(CS)`, `wave_size(32)`: assembler metadata selecting the GPU family, compute shader type, and wave32 execution.
- SGPRs:
  - `s0`: checked for a firmware-provided flag indicating whether VGPR/LDS cleaning should occur.
  - `s1`: used to test the `first_wave` bit for LDS clearing.
  - `s2`: loop counter and mask scratch.
  - `m0`: indirect register index for `v_movreld_b32` and `s_movreld_b32`.
- VGPRs:
  - `v0` through `v7`: repeatedly written indirectly to cover VGPRs 0 through 63.
  - `v1` is also used as the LDS address during the LDS loop.
  - `v[2:5]` provide zero source data for LDS writes after VGPR clearing.

## Control Flow

The shader starts with `S_BARRIER` so all waves in the workgroup are launched before any wave can finish. It then compares `s0` with `1`; if the flag is not set, it skips VGPR and LDS cleaning and proceeds to SGPR cleanup.

When enabled, it clears VGPRs in an indirect loop. `m0` is advanced through offsets while eight `v_movreld_b32` writes per iteration clear the 64 VGPR allocation. Next it checks bit 31 from `s1`; only the first wave of the workgroup clears LDS. The LDS pass enables all lanes, derives a lane address with `v_mbcnt` instructions, writes four double-dword chunks per lane with `ds_write2_b64`, advances by `0x400`, and repeats 64 times to cover the 64 KB LDS block.

All waves then enter the SGPR scrub loop. `m0` starts at `0x68`, and four `s_movreld_b32` writes per iteration clear SGPRs 0 through 107. Finally the shader clears VCC and TTMP0 through TTMP15 before `s_endpgm`.

## Dependencies

- Depends on GFX10.1 assembler support for `v_movreld_b32`, `s_movreld_b32`, DS writes, wave32 mode, and TTMP/VCC register names.
- Depends on firmware setting `COMPUTE_USER_DATA_0`/SGPR state so `s0` and `s1` carry the expected enable and first-wave information.
- The compiled output is represented by `gfx_10_1_10_cleaner_shader_hex` in the paired cleaner shader header.

## Integration Points

- Intended to be compiled into the binary blob consumed by AMDGPU cleaner-shader infrastructure.
- Launch assumptions are documented in-file: 32 waves per CU, 16 per SIMD, wave32, 64 VGPRs per wave, CU mode, and two workgroups per WGP to cover all LDS.
- The leading barrier is an integration contract with SPI/workgroup launch behavior; removing it can let early waves exit before every wave slot is scrubbed.

## Risks

- The conditional path depends on exact SGPR conventions. If firmware changes where the enable or first-wave bits are placed, VGPR/LDS cleaning can be skipped or run incorrectly.
- LDS coverage assumes 64 KB per workgroup and the documented CU/WGP mapping.
- The SGPR loop uses indirect scalar writes and must not clobber the loop state before the intended range is cleared.
- Comments mention theoretical timing and launch configuration, but there is no machine-readable validation that dispatch parameters match those assumptions.

## Test/Build Signals

- Assembler output should match the GFX10.1.10 hex blob used by the driver.
- Functional testing should launch the cleaner shader in the AMDGPU isolation path and verify no GPU hang, all waves complete, and sensitive register/LDS state is cleared.
- Build-time signal is limited to successful shader assembly when this source is compiled manually; the kernel consumes the prebuilt hex array rather than this assembly source directly.
