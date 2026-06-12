# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/cikd.h

## Purpose
`cikd.h` is a CIK-era hardware definition header. It centralizes register offsets, bit encodings, PM4 packet constructors/opcodes, SDMA packet constructors/opcodes, display/audio instance offsets, tiling and graphics format constants, memory type values, and raster configuration masks used by CIK AMDGPU code.

## Important APIs/data structures
The most important macros include memory-type masks for `MC_SEQ_MISC0`, display/audio/HPD instance offsets, `PIPEID`/`MEID`/`VMID`/`QUEUEID`, PM4 helpers `PACKET0`, `PACKET2`, `PACKET3`, `PACKET3_COMPUTE`, many `PACKET3_*` opcodes and field encoders, SDMA offsets and `SDMA_MAX_INSTANCE`, `SDMA_PACKET`, SDMA opcode/sub-opcode encoders, VCE command constants, KFD SDMA queue offset, `MTYPE_CACHED` and `MTYPE_NONCACHED`, and raster map field macros.

## Control flow
The header has no runtime control flow. It provides preprocessor constants and one anonymous enum for memory type values.

## Dependencies
Some macros assume generic bitfield helpers such as `REG_SET` are available from including AMDGPU headers. It also references register names such as `mmSDMA0_RLC1_RB_CNTL` and `mmSDMA0_RLC0_RB_CNTL`, which must be provided by the generated register headers included before or alongside this file in users.

## Integration points
`cik.c`, `cik_ih.c`, and `cik_sdma.c` include this header for CIK-specific register and packet encodings. SDMA command emission in `cik_sdma.c` uses `SDMA_PACKET` and SDMA opcode constants. Graphics command submission and clear-state users can use PM4 packet definitions. Display code can use the CRTC, HPD, and audio endpoint offsets.

## Risks
These constants are hardware ABI. Incorrect values produce invalid command streams or wrong register programming. Several field macros do not mask their inputs, so callers must pass valid values. The include guard is `CIK_H`, which is similar to but distinct from `__CIK_H__` in `cik.h`; include-order confusion is possible for humans even though the guards do not collide.

## Test/build signals
Build validation is broad compile coverage of users that emit PM4/SDMA packets or program CIK registers. Runtime signals are indirect: valid SDMA ring tests, correct PM4 command execution, stable display offset programming, and absence of illegal-instruction interrupts caused by malformed packet construction.
