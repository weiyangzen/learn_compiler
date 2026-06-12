# Research: sources/linux/drivers/gpu/drm/v3d/v3d_irq.c

## Purpose
Manages V3D hardware interrupts, fence signaling, MMU fault handling, overflow-memory work, IRQ request setup, and interrupt mask reset.

## Important APIs and Data Structures
Defines core and hub IRQ masks, `v3d_irq_init()`, `v3d_irq_enable()`, `v3d_irq_disable()`, and `v3d_irq_reset()`. Static handlers process core IRQs, hub IRQs, and out-of-memory work. Uses `v3d_queue_state`, `v3d_fence`, workqueues, and register macros.

## Control Flow
IRQ init requests platform IRQs according to generation/resource layout, initializes overflow-memory work, and enables interrupt masks. Core IRQ handling clears status bits and signals bin/render/CSD fences. Hub IRQ handling clears MMU faults, TFU completion, and other hub events, and may schedule overflow-memory recovery. Fence signaling updates job stats and wakes the DMA fence. Reset re-enables masks after hardware reset.

## Dependencies
Depends on Linux platform IRQ APIs, scheduler clock, DRM print helpers, V3D trace hooks, V3D registers, fences, MMU flush, and BO allocation for overflow recovery.

## Integration Points
Initialized from `v3d_drv.c`; signals fences created by `v3d_fence.c`; calls MMU and BO helpers from `v3d_mmu.c` and `v3d_bo.c`; participates in reset from `v3d_gem.c`.

## Risks
Interrupt mask differences across generations are error-prone. Signaling assumes `active_job` is valid for the queue. Fault handling must avoid interrupt storms.

## Test and Build Signals
Signals include successful IRQ request, job completion fence signaling, MMU fault diagnostics, reset mask restoration, and no spurious unhandled IRQ loops.
