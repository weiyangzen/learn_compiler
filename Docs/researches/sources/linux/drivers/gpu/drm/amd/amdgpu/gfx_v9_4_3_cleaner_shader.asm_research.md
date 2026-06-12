# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_4_3_cleaner_shader.asm

## Purpose
This assembly source documents the MI300/GFX 9.4.3 cleaner shader used to clear sensitive GPU execution state. It is designed to clear VGPRs, lower SGPRs, LDS, selected special SGPR state, and a second SGPR range through two separately launched kernels controlled by `s0`.

## Important APIs and Data Structures
The file is not C API code. Its important interface is the shader binary contract consumed by firmware/CP: a compute shader using wave64, SGPR flags, `S_BARRIER`, `S_SETHALT`, indexed VGPR/SGPR moves, LDS `ds_write2_b64`, and `s_endpgm`. The generated machine words are represented separately in `gfx_v9_4_3_cleaner_shader.h`.

## Control Flow
The shader begins by comparing `s0` against `1`. If the bit is set, it executes the VGPR/LDS/lower-SGPR path: synchronize the workgroup, clear VGPRs through indexed VGPR writes, let the first wave clear LDS, then clear SGPRs and special state such as flat scratch, VCC, and TTMP registers. If the branch is taken to `label_0023`, it halts first, then clears the remaining SGPR allocation range after CP releases the halted waves.

## Dependencies
The shader depends on MI300 wave64 execution, CP launch parameters, SGPR `s0`/`s1` conventions, SPI resource reservation behavior, LDS size assumptions, and assembler support for the listed AMD GPU ISA instructions. It also depends on the C header staying synchronized with the assembled instruction stream.

## Integration Points
The shader is embedded as a dword array in `gfx_v9_4_3_cleaner_shader.h`, selected by `gfx_v9_4_3.c`, loaded through generic AMDGPU cleaner shader setup, and launched through the compute ring `PACKET3_RUN_CLEANER_SHADER` path.

## Risks
The source comments describe tight launch assumptions: four wave64 waves per SIMD for VGPR/LDS/lower-SGPR cleaning, and 24 waves per workgroup for remaining SGPRs. Barrier behavior is explicitly unsuitable for the second mode, so CP halt/unhalt ordering is critical. Any change to wave count, SGPR allocation, LDS layout, or encoded binary synchronization can leave state uncleared.

## Test and Build Signals
Assembly correctness is indirectly signaled by the header binary matching this source, successful cleaner shader initialization in the driver, and runtime completion of `PACKET3_RUN_CLEANER_SHADER` without hangs. Security-oriented validation would require state-clearing tests that inspect or stress register/LDS residue across contexts.
