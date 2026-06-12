# Research: sources/linux/drivers/gpu/drm/nouveau/nv84_fence.c

## Purpose
Implements NV84+ fence handling with per-channel semaphore slots in a shared BO and GPU virtual mappings.

## Important APIs/data structures
Exports `nv84_fence_context_new()` and `nv84_fence_create()`. Internal state uses `nv84_fence_priv`, `nv84_fence_chan`, a shared fence BO, `nouveau_vma` mappings, optional suspend snapshot storage, and emit/sync 32-bit semaphore callbacks.

## Control flow
Creation allocates a fence BO sized at 16 bytes per channel, chooses VRAM when available or coherent GART otherwise, and installs suspend/resume/context callbacks. Context creation maps the BO into the channel VMM and seeds the sequence from its slot. Emit writes a release semaphore to the channel's slot; sync waits on the previous channel's slot. Context deletion writes back the latest sequence and releases the VMA.

## Dependencies
Depends on Nouveau VMM/VMA helpers, BO allocation, push206e/NV826F method macros, common fence code, and runlist channel ID bases.

## Integration points
Serves as the base for NVC0 fence code, and integrates with channel VMM setup and interrupt/event handling through `base.uevent = true`.

## Risks
Channel-slot address calculation depends on runlist IDs and total channel count. System-memory fallback must remain coherent. Suspend snapshot allocation failure causes suspend refusal.

## Test/build signals
Test with many channels/runlists, VRAM-less fallback, suspend/resume, inter-channel sync, and context churn. Build needs NV826F method definitions.
