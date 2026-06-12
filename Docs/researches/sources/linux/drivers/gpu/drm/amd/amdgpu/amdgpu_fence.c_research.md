# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_fence.c

## Purpose
This file implements AMDGPU ring fence tracking. Fences provide completion signaling for GPU command submissions, drive scheduler waits, power-management drain checks, reset recovery, debugfs diagnostics, and forced completion during teardown.

## Important APIs and Data Structures
Key APIs include `amdgpu_fence_emit()`, `amdgpu_fence_emit_polling()`, `amdgpu_fence_process()`, `amdgpu_fence_wait_empty()`, `amdgpu_fence_wait_polling()`, `amdgpu_fence_count_emitted()`, `amdgpu_fence_driver_init_ring()`, `amdgpu_fence_driver_start_ring()`, `amdgpu_fence_driver_hw_init()`, `amdgpu_fence_driver_hw_fini()`, `amdgpu_fence_driver_sw_fini()`, `amdgpu_fence_driver_set_error()`, `amdgpu_fence_driver_force_completion()`, and queue-reset helpers for backing up and re-emitting unprocessed ring commands. The central structures are `struct amdgpu_ring`, `struct amdgpu_fence`, and `struct amdgpu_fence_driver`.

## Control Flow
Fence emission increments a ring sequence, initializes a `dma_fence`, writes a hardware fence packet, takes a runtime PM reference, waits for any slot reuse hazard, records a timestamp, and stores the fence in an RCU-protected ring slot. Interrupts or fallback timers call `amdgpu_fence_process()`, which reads the GPU-written sequence, advances `last_seq`, signals completed fences, drops references, and releases runtime PM. Hardware init enables fence IRQs, while hardware fini waits for empty rings or force-completes on failure. Reset handling can mark guilty-context fences, back up unprocessed commands, and re-emit work from other contexts.

## Dependencies
The code depends on DMA fence core, RCU, timers, runtime PM, DRM scheduler, AMDGPU ring packet emission, IRQ get/put, UVD firmware layout for special fence placement, reset-domain state, and debugfs.

## Integration Points
Command submission, scheduler entities, runtime suspend, GPU recovery, ring initialization, and debugfs all rely on this file. `amdgpu_drv.c` runtime suspend calls `amdgpu_fence_wait_empty()` for every ready ring before suspending.

## Risks
Sequence wrap and ring-slot reuse are handled with masks and waits; errors here can signal the wrong fence. Missing runtime PM put paths can keep devices awake, while premature puts can suspend active rings. Fallback timers cover interrupt loss but can hide IRQ regressions. Reset re-emission must preserve non-guilty work while canceling guilty context fences.

## Test and Build Signals
Build coverage is broad AMDGPU compilation with debugfs and multiple IP blocks. Runtime signals include command submissions completing, no fence timeout warnings, successful runtime suspend after idle rings, debugfs fence counters advancing, GPU reset recovery preserving unrelated contexts, and no leaked fence references on unload.
