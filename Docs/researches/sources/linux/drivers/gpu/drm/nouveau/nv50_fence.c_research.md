# Research: sources/linux/drivers/gpu/drm/nouveau/nv50_fence.c

## Purpose
Provides the NV50 fence backend, reusing NV10 reference fences and NV17-style semaphore sync with NV50 DMA object semantics.

## Important APIs/data structures
Exports `nv50_fence_create()` and defines `nv50_fence_context_new()`. Uses `nv10_fence_priv`, `nv10_fence_chan`, a shared VRAM BO, and per-channel `fenceCtxDma` NVIF semaphore objects.

## Control flow
Creation allocates fence private state, installs destructor/resume/context callbacks, allocates a one-page VRAM BO, and initializes its first word. Per-channel context creation installs NV10 emit/read and NV17 sync callbacks, then creates an `NV_DMA_IN_MEMORY` object spanning the shared BO.

## Dependencies
Depends on common fence code, `nv10_fence.h`, Nouveau BO helpers, NVIF object construction, `cl0002`, and NV50 display include context.

## Integration points
Selected for NV50-class hardware. Shares destruction and resume helpers with NV17/NV10 code, preserving a common fence timeline abstraction across chip generations.

## Risks
The only substantive difference from NV17 is DMA target/class usage, so accidental cross-use can break semaphore visibility. BO allocation failure must call the shared destructor safely.

## Test/build signals
Runtime signals are channel context creation, semaphore waits between channels, resume sequence restoration, and proper BO unpin/delete on driver teardown.
