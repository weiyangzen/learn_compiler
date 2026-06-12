# Research: sources/linux/drivers/gpu/drm/etnaviv/etnaviv_gpu.h

## Purpose
`etnaviv_gpu.h` defines the primary Etnaviv GPU state container, chip identity fields, event state, security modes, GPU lifecycle states, MMIO helpers, and public GPU-facing APIs used by submit, scheduler, MMU, perfmon, and driver glue code.

## Important APIs/Data Structures
`struct etnaviv_chip_identity` records model, revision, product/customer/ECO IDs, feature bitfields, shader/stream/cache/thread dimensions, pixel pipes, NN cores, and varying limits. `struct etnaviv_gpu` holds DRM/device pointers, scheduler, command buffer, event slots, fence timeline, MMU context, clocks, reset, runtime state, and thermal scaling data. Inline helpers are `gpu_write()`, `gpu_read()`, `gpu_write_power()`, and `gpu_read_power()`.

## Control Flow
This header has no independent runtime flow. It enables callers to read/write MMIO registers and invokes special handling for FE register reads and older GC300 power-register offsets.

## Dependencies
It includes Etnaviv command buffer, GEM, MMU, driver-private definitions, and generated `common.xml.h`/`state.xml.h` register macros. It forward-declares submit, vram mapping, regulator, clocks, reset controls, and platform driver objects.

## Integration Points
All core Etnaviv files share `struct etnaviv_gpu`. Submit and scheduler use fence/event fields, MMU code updates `mmu_context`, GPU init fills `identity`, and perfmon reads feature/pixel-pipe data.

## Risks
The structure is a shared synchronization boundary: incorrect locking around `lock`, `sched_lock`, event spinlock, and fence spinlock can corrupt GPU state. Register helpers hide hardware quirks, so bypassing them may break FE reads or GC300 power access.

## Test/Build Signals
Build signals come from all Etnaviv translation units that include this header. ABI-adjacent risks are compile-time struct-field users and runtime param queries that depend on fully populated `identity`.
