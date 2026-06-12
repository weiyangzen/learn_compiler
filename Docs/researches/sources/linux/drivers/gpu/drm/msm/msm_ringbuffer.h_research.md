# Research: sources/linux/drivers/gpu/drm/msm/msm_ringbuffer.h

## Purpose
This header defines MSM GPU ringbuffer memory layouts, helper macros, and `struct msm_ringbuffer` shared by GPU core and generation-specific submit code.

## Important APIs/Data Structures
Important macros are `rbmemptr()`, `rbmemptr_stats()`, `MSM_GPU_SUBMIT_STATS_COUNT`, and `OUT_RING()`. Structures include `struct msm_gpu_submit_stats`, `struct msm_rbmemptrs`, `struct msm_cp_state`, and `struct msm_ringbuffer`. It declares `msm_ringbuffer_new()` and `msm_ringbuffer_destroy()`.

## Control Flow
The header does not own major control flow. `OUT_RING()` appends a 32-bit word to the ring's staging pointer and wraps at the ring end; the eventual flush path commits `next` to hardware-specific write pointers.

## Dependencies
It depends on DRM GPU scheduler types, MSM driver helpers, MSM fence contexts, and GPU constants from `msm_gpu.h`.

## Integration Points
`msm_gpu.c` reads memptr fences/stats and tracks active submits. `msm_ringbuffer.c` allocates and initializes the structure. Adreno generation code uses `OUT_RING()` and memptr offset helpers to emit command packets and hardware stats addresses.

## Risks
Memptr layout is hardware-visible and includes newer A7xx BV fields, so incompatible layout changes can break firmware/hardware communication. `OUT_RING()` assumes callers manage available space and flush semantics. Ring submit lists are protected by `submit_lock`, while preemption/wptr updates use `preempt_lock`.

## Test/Build Signals
Signals include correct fence/stat updates in memptrs, command emission wraparound, and generation-specific code compiling against the shared layout.
