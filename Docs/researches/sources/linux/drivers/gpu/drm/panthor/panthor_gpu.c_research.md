# Research: sources/linux/drivers/gpu/drm/panthor/panthor_gpu.c

## Purpose
Manages the Panthor GPU register block: GPU IRQ handling, DMA mask setup, L2 coherency/configuration, block power transitions, cache flushes, soft reset, and GPU suspend/resume helpers.

## Important APIs and Data Structures
Private `struct panthor_gpu` stores the generated GPU IRQ object, pending request lock/bitmap, waitqueue for acknowledged requests, and cache flush mutex. Public APIs include init/unplug, suspend/resume, block power on/off, L2 power on/off, cache flush, soft reset, and power-changed IRQ enable/disable. The file instantiates `PANTHOR_IRQ_HANDLER(gpu, GPU, panthor_gpu_irq_handler)`.

## Control Flow
Init allocates state, initializes synchronization, sets max DMA segment size and DMA mask from GPU PA bits, requests the named `gpu` IRQ, and enables core GPU interrupt masks. The IRQ handler clears status, traces power state if enabled, logs GPU/protected faults, clears matching pending request bits, and wakes waiters. Cache flush serializes operations, marks `GPU_IRQ_CLEAN_CACHES_COMPLETED` pending, writes a flush command, waits for IRQ or raw status, and schedules reset on timeout. Soft reset similarly waits for `GPU_IRQ_RESET_COMPLETED`. Suspend either soft-resets or powers down L2 on fast reset, then suspends IRQ; resume restores IRQ and powers L2.

## Dependencies
Depends on Panthor device/HW/register helpers, platform IRQ lookup, DMA mapping APIs, Linux waitqueues/spinlocks/mutexes, tracepoints, and exception naming from `panthor_device.c`.

## Integration Points
Initialized by `panthor_device_init()` after hardware info is known. HW abstraction delegates v10-v13 reset/L2 operations to this file. Firmware init/resume depends on L2 power-on. MMU and scheduler paths can rely on cache flush and reset behavior. Power tracing registration in `panthor_hw.c` toggles power-change IRQ events here.

## Risks
Pending request bitmap updates must be protected by `reqs_lock` to avoid missed wakeups. Cache flush and reset timeouts trigger or imply reset paths; false timeouts can destabilize the device. Current L2 power-on only uses the first core group when multiple L2 groups exist. Coherency/L2 ASN hash configuration must happen before L2 power-up and only on supported architectures.

## Test and Build Signals
Build requires trace definitions, register macros, and generated IRQ macro support. Runtime signals include successful GPU IRQ request, fault logs with decoded exception names, cache flush completion under VM operations, soft reset completion, and suspend/resume without IRQ-mask races.
