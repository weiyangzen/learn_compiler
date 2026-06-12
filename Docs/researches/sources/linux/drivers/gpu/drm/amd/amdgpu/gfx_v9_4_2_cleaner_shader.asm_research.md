# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_4_2_cleaner_shader.asm

## Purpose

This file is the readable assembly source for the MI200/GFX 9.4.2 cleaner shader. The shader is designed to clear LDS, SGPRs, VGPRs, VCC, flat scratch, and TTMP registers as part of a GPR/LDS cleanup strategy. Comments describe a two-kernel scheme: one dispatch clears VGPRs, LDS, and lower SGPRs, while another clears remaining SGPRs.

## Important APIs/Data Structures

- `shader main`, `asic(MI200)`, `type(CS)`, and `wave_size(64)`: define the shader entry, target ASIC, compute-shader type, and wave size.
- SGPR inputs are used as control values. The comments identify `s0` as a firmware/user-data-controlled selector for VGPR/LDS cleaning and `s1` as containing first-wave/workgroup metadata.
- The shader uses GFX assembly instructions including `s_cmp_eq_u32`, `s_cbranch_scc0`, `S_BARRIER`, `s_set_gpr_idx_on`, `s_set_gpr_idx_idx`, `ds_write2_b64`, `s_movreld_b32`, `s_sethalt`, and `s_endpgm`.
- Labels such as `label_0005`, `label_001F`, `label_clean_sgpr_1`, and `label_sgpr_loop1` structure the loops and branches.

## Control Flow

At entry, the shader compares `s0` with `1`. If the comparison fails, control jumps to `label_0023`, halts with `s_sethalt 1`, then clears SGPRs and selected special registers before ending. If the comparison succeeds, the shader uses a barrier to ensure all waves are launched, loops over indexed VGPR writes to zero groups of VGPRs, checks whether the wave is the first wave in the workgroup, and if so clears LDS using DS writes across the address space. It then clears SGPRs in a loop via relative SGPR moves, zeros flat scratch, VCC, and TTMP registers, and exits.

## Dependencies

The assembly depends on the MI200/GFX 9.4.2 ISA and the assembler syntax implied by the `shader` block. It also depends on dispatch-time register setup by the driver/firmware: user data must carry the selector, workgroup dimensions must provide the intended wave coverage, and resource registers must allocate enough VGPR/SGPR/LDS state for the cleaning strategy.

## Integration Points

- The compiled dword form is represented by `gfx_9_4_2_cleaner_shader_hex` in `gfx_v9_0_cleaner_shader.h`.
- The logic corresponds to the shader dispatch and wave-coverage coordination in `gfx_v9_4_2.c`, although that C file also embeds several Aldebaran-specific shader arrays for SGPR/VGPR init.
- Driver code must launch this as a compute shader with wave64 semantics and appropriate workgroup layout so every CU/SIMD/register range is covered.

## Risks

- The comments mention changing the entry name for compilation, so build tooling must know whether this source is authoritative or only documentary input for the embedded hex.
- Hardware assumptions are narrow: MI200 wave64 behavior, SGPR allocation ranges, LDS size, and barrier limitations are baked into the algorithm.
- The halted-wave path requires an external unhalt/release mechanism. If dispatch coordination fails, waves can remain halted or cleanup can be incomplete.
- Any mismatch between this assembly and the checked-in hex array can make debugging difficult because the runtime path may execute stale binary code.

## Test/Build Signals

- Assembly build signals would include successful assembly for `asic(MI200)` and byte-for-byte or instruction-equivalent comparison with the embedded hex array.
- Runtime signals include dispatch completion, no stuck halted waves, and expected clearing of VGPRs, SGPRs, LDS, VCC, flat scratch, and TTMP state.
- Coverage validation should confirm the launch configuration reaches every intended CU/SIMD/wave allocation range.
