# Research: sources/linux/drivers/gpu/drm/nouveau/nvc0_fence.c

## Purpose
Specializes the NV84 fence backend for NVC0/Fermi semaphore method encoding.

## Important APIs/data structures
Exports `nvc0_fence_create()`. Internal helpers `nvc0_fence_emit32()` and `nvc0_fence_sync32()` replace the inherited `nv84_fence_chan` emit/sync callbacks after `nv84_fence_context_new()`.

## Control flow
Creation calls `nv84_fence_create()` and then overrides `priv->base.context_new`. Per-channel context creation delegates to NV84 setup for BO/VMA allocation, then substitutes NVC0-specific release and acquire methods. Emit pushes `NV906F_SEMAPHORED` release with WFI enabled and 16-byte payload; sync pushes acquire-greater-or-equal with acquire switch enabled.

## Dependencies
Depends on NV84 fence structures/helpers, Nouveau push macros, `nvif/push906f.h`, and `cl906f` class definitions.

## Integration points
Used by Fermi-class channel fencing while preserving the shared BO/VMA storage model from NV84.

## Risks
Method bit differences from NV84 are small but critical; wrong release/acquire flags can hang channels or miss interrupts. Delegated NV84 context setup must succeed before callback replacement.

## Test/build signals
Build checks NVC0 class macros. Runtime tests should cover fence emit/read, inter-channel sync, non-stall interrupt delivery, and suspend/resume inherited from NV84.
