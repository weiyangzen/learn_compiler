# Research: sources/linux/drivers/gpu/drm/nouveau/gv100_fence.c

## Purpose
- Provides GV100-specific fence emission and synchronization hooks for Nouveau channels.
- Extends the existing NV84 fence infrastructure with Volta-class semaphore methods and memory barrier behavior.

## Important APIs/Data Structures
- `gv100_fence_emit32()` releases a 32-bit fence payload to a GPU virtual address, performs a system memory barrier, and emits a non-stall interrupt.
- `gv100_fence_sync32()` waits until a 32-bit semaphore payload is greater than or equal to the requested sequence.
- `gv100_fence_context_new()` installs those callbacks into `struct nv84_fence_chan` after the base context is created.
- `gv100_fence_create()` installs the GV100 context constructor after `nv84_fence_create()` succeeds.

## Control Flow
- Fence creation starts with `gv100_fence_create()`, which initializes the base fence private object and overrides `context_new`.
- Per-channel setup calls `gv100_fence_context_new()`, then normal fence operations call the installed emit/sync callbacks.
- Both callbacks reserve push-buffer space, write NVC36F semaphore method groups, kick the push buffer, and return any push-space error.

## Dependencies
- Depends on Nouveau driver, DMA, fence, and display headers plus `nvif/push906f.h` and `nvhw/class/clc36f.h`.
- Uses kernel `upper_32_bits()` and `lower_32_bits()` helpers for 64-bit semaphore addresses.

## Integration Points
- Integrates GV100 channels with the common Nouveau fence API by replacing only the operations that differ from NV84.
- Coordinates GPU/CPU visibility through NVC36F semaphore release/acquire and `SYS_MEMBAR` programming.

## Risks
- Semaphore method fields are ordering-sensitive; a missing WFI release or memory barrier can expose stale writes.
- Push-space counts must cover all method/data words.
- The sync path uses acquire-circular-GEQ semantics, so sequence wrap behavior depends on the broader fence design.

## Test/Build Signals
- Build validates NVC36F macro names and `nv84_fence_*` structure compatibility.
- Runtime signals include fence completion, cross-channel sync behavior, non-stall interrupts, and lack of GPU hangs around command submission.
