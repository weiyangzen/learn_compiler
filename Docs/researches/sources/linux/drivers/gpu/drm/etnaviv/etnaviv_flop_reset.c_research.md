# Research: sources/linux/drivers/gpu/drm/etnaviv/etnaviv_flop_reset.c

## Purpose
This file implements a PPU-based flop reset workaround for selected Vivante GPUs. It prepares a small payload buffer containing image data and shader instructions and emits command-stream state to execute the reset workload.

## Important APIs/Data Structures
APIs are `etnaviv_flop_reset_ppu_require`, `etnaviv_flop_reset_ppu_init`, and `etnaviv_flop_reset_ppu_run`. Important constants define image dimensions, shader instruction count, aligned offsets, and buffer size. `etnaviv_flop_reset_db[]` lists chip model/revision pairs that require the workaround. The module parameter `force_flop_reset` can force the path when PIPE_3D exists.

## Control Flow
Requirement detection scans the chip database, then optionally honors the force parameter after checking 3D pipe support. Initialization allocates a persistent `struct etnaviv_cmdbuf`, reserves space from the command-buffer suballocator, fills input image data, and copies a fixed shader instruction sequence. Runtime execution computes the GPU VA of the payload and emits state loads for OpenCL mode, uniforms, shader instruction address/ranges, workgroup configuration, kicker, and cache flushes into the GPU ring command buffer.

## Dependencies
The file depends on command emission helpers, command-buffer suballocation, GPU identity fields, generated 3D state macros, common feature bits, and DRM private state.

## Integration Points
`etnaviv_buffer_init` invokes `etnaviv_flop_reset_ppu_run` when the current GPU identity requires it. Driver bind/unbind owns the persistent payload buffer through `etnaviv_drm_private.flop_reset_data_ppu`.

## Risks
The workaround is hardware-specific and depends on exact model/revision matching, shader instructions, register programming, and alignment. Forcing it on unsupported hardware is rejected when PIPE_3D is missing, but forcing on otherwise untested 3D GPUs may still hang hardware. Initialization failure leaves runtime execution unable to run and logs an error.

## Test/Build Signals
Build signals include generated HALTI5/3D state macros and command helpers. Runtime signals include payload allocation during bind, reset commands emitted at ring initialization for matching chips, force parameter logs, and no GPU hangs during early command-buffer startup.
