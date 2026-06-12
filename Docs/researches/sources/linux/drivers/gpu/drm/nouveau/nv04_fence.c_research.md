# Research: sources/linux/drivers/gpu/drm/nouveau/nv04_fence.c

## Purpose
Provides the earliest NV04 software-object fence backend for Nouveau channels.

## Important APIs/data structures
Defines `nv04_fence_create()` plus private `nv04_fence_chan` and `nv04_fence_priv` wrappers around common `nouveau_fence_chan` and `nouveau_fence_priv`. Channel callbacks are emit, sync, read, context_new, and context_del.

## Control flow
Fence creation allocates driver fence private state and installs context callbacks. Per-channel context creation allocates a fence context and points emit/read/sync to NV04-specific functions. Emit writes the sequence to NV_SW method `0x0150`; read queries `NV04_NVSW_GET_REF`; sync is unsupported and returns `-ENODEV`.

## Dependencies
Depends on Nouveau DMA push helpers, common fence code, NVIF method invocation, and `push006c` macros.

## Integration points
Selected by chipset-specific fence setup for pre-NV10 style hardware. It feeds the common Nouveau fence timeline through hardware/software object reference values.

## Risks
No cross-channel sync support means callers must tolerate `-ENODEV` or choose a newer backend where hardware semaphores exist. Method failures are only warned in read paths.

## Test/build signals
Build requires NV_SW method definitions. Runtime signals are fence sequence emission, readback progress, and correct context cleanup on channel destruction.
