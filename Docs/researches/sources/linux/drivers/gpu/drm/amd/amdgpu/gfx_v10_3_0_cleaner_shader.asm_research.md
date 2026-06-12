# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v10_3_0_cleaner_shader.asm

## Purpose

This file is the assembly source for the GFX10.3 cleaner shader. It is a compute shader used to clear LDS, SGPRs, VGPRs, flat scratch registers, VCC, and TTMP registers as part of GPU state cleanup and isolation workflows.

## Important APIs/Data Structures

- `shader main`: shader entry point.
- `asic(GFX10)`, `type(CS)`, `wave_size(32)`: assembler metadata for a GFX10 compute shader running wave32.
- SGPR/control registers:
  - `s0`: contains the threadgroup/first-wave information used for LDS-cleaning selection.
  - `s2`: loop counter and first-wave mask scratch.
  - `m0`: indirect register addressing index.
  - `exec_lo`/`exec_hi`: forced to all lanes active for LDS writes.
  - `flat_scratch_lo` and `flat_scratch_hi`: explicitly zeroed near the end.
- VGPRs:
  - `v0` through `v7`: indirect VGPR clearing group.
  - `v1`: lane-derived LDS address.
  - `v[2:5]`: source operands for double-dword LDS zero writes.

## Control Flow

The shader starts with `S_BARRIER` to wait for all waves in the workgroup. It clears VGPRs 0 through 63 via an unrolled indirect loop: eight `v_movreld_b32` instructions run per iteration while `s2` and `m0` walk backward through the VGPR index space.

After VGPR clearing, the shader masks bit 31 of `s0` to detect the first wave of the workgroup. Non-first waves skip LDS clearing. The first wave enables all lanes, computes per-lane LDS addresses from lane counts, and loops 64 times writing four double-dword regions per lane using `ds_write2_b64`, advancing by `0x400` per iteration to cover 64 KB.

All waves then clear SGPRs 0 through 107 using `s_movreld_b32` with `m0` as the indirect index. The tail clears flat scratch low/high, VCC, and TTMP0 through TTMP15 before `s_endpgm`.

## Dependencies

- Depends on GFX10.3-compatible assembler semantics for the listed scalar/vector/DS instructions.
- Depends on firmware dispatching 32 wave32 waves per CU with 64 VGPRs each and 64 KB LDS allocation, as documented in the comments.
- The assembled representation is embedded in `gfx_10_3_0_cleaner_shader_hex` in the cleaner shader header.

## Integration Points

- Pairs with the GFX10 cleaner shader binary header and AMDGPU runtime cleaner shader launch logic.
- The shader's launch contract is part of queue isolation and state cleanup: all wave slots must be occupied so per-wave state is scrubbed.
- The first-wave LDS behavior relies on compute resource setup that exposes the first-wave bit in `s0`.

## Risks

- The comment says "complitaion" and mentions toggling shader entry names for compilation; this suggests the file may be manually assembled and could drift from the checked-in hex.
- Incorrect first-wave bit interpretation would either leave LDS uncleared or have multiple waves redundantly writing LDS.
- This GFX10.3 version clears `flat_scratch_lo/hi`, unlike the GFX10.1 source where those operations are commented out; using the wrong blob across ASICs could alter expected scratch behavior.
- The hardcoded LDS size and wave occupancy assumptions are sensitive to dispatch configuration.

## Test/Build Signals

- Manual shader assembly should produce the `gfx_10_3_0_cleaner_shader_hex` dword sequence.
- Runtime validation should verify cleaner shader completion under queue isolation/reset and inspect that VGPR, SGPR, flat scratch, VCC, TTMP, and LDS state are zeroed.
- Failure signals include CP/MEC hangs after `PACKET3_RUN_CLEANER_SHADER`, poisoned per-wave state after context transitions, or incorrect LDS cleanup on GFX10.3 ASICs.
