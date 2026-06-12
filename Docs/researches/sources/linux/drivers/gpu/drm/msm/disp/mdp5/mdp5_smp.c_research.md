# Research: sources/linux/drivers/gpu/drm/msm/disp/mdp5/mdp5_smp.c

## Purpose
`mdp5_smp.c` implements MDP5 Shared Memory Pool management. SMP blocks are shared latency-buffer memory blocks assigned to pipe clients based on framebuffer format and width, then programmed into non-double-buffered hardware registers across atomic commit prepare and completion phases.

## Important APIs/Data Structures
The private `struct mdp5_smp` stores the DRM device, reserved block counts per client, block count/size, cached allocation registers, and cached FIFO watermarks per pipe. Public functions are `mdp5_smp_init()`, `mdp5_smp_calculate()`, `mdp5_smp_assign()`, `mdp5_smp_release()`, `mdp5_smp_prepare_commit()`, `mdp5_smp_complete_commit()`, and `mdp5_smp_dump()`. `pipe2client()` maps a pipe and plane index to hardware SMP client ids, and `smp_request_block()` allocates bitmap blocks.

## Control Flow
Initialization copies reserved block state from hardware configuration into the active global SMP state. Plane atomic check calls `mdp5_smp_calculate()` to pack required blocks per component and `mdp5_smp_assign()` to allocate those blocks in the new global state. Release clears per-client block bitmaps and marks the pipe as released. During prepare commit, assigned pipes update cached SMP allocation registers and FIFO thresholds, then write allocation and FIFO registers. During complete commit, released pipes have FIFO thresholds zeroed after old scanout is finished. Dump prints per-pipe/client block usage and total availability.

## Dependencies
The file depends on DRM fourcc/format metadata, DRM printer utilities, MDP5 KMS/global state, generated SMP register macros, MDP5 configuration (`mdp5_cfg->smp.clients`), pipe client counts, and bitmap helpers.

## Integration Points
Pipe assignment in `mdp5_pipe.c` calls SMP assignment and release. KMS commit hooks in `mdp5_kms.c` call prepare and complete phases. Plane check in `mdp5_plane.c` calculates block needs from the active framebuffer format and width. Atomic state printing routes through `mdp5_smp_dump()`.

## Risks
SMP allocation registers are not double-buffered, so releasing too early can corrupt active scanout; the two-phase update is essential. Allocation uses global bitmaps and reserved block counts; incorrect reserved configuration can overcommit or strand blocks. The implementation assumes client ordering for VIG Y/Cr/Cb components and collapses newer chroma handling to fewer clients based on `chroma_sample`. The number of cached allocation registers must cover maximum hardware block counts.

## Test/Build Signals
Runtime signals include stable scanout when planes are added/removed, no underflow when changing YUV/RGB formats, correct atomic dump totals, and proper failure logs when blocks are exhausted. Build coverage should include SoCs with `MDP_CAP_SMP` and non-SMP SoCs to ensure conditional paths remain valid.
