# Research: sources/linux/drivers/gpu/drm/nouveau/nouveau_fence.h

## Purpose
`nouveau_fence.h` defines Nouveau's `dma_fence` wrapper, per-channel fence context, and per-generation fence backend interface.

## Important APIs/Data Structures
`struct nouveau_fence` embeds `struct dma_fence`, list linkage, RCU channel pointer, and a timeout. `struct nouveau_fence_chan` holds the pending/flip lists, sequence/context IDs, backend callbacks for emit/sync/read/32-bit operations, event work, NVIF event, refcount, and state flags. `struct nouveau_fence_priv` is the device-wide backend with dtor/suspend/resume/context hooks and a `uevent` capability flag.

## Control Flow
The declared API creates, emits, waits on, syncs, and unreferences fences. Context helpers initialize, kill, delete, and free channel contexts. Generation-specific creation functions install the appropriate fence backend.

## Dependencies
It depends on Linux `dma-fence`, NVIF events, Nouveau channels, BOs, VMA state, and per-generation fence implementations such as nv04/nv10/nv84/nvc0/gv100.

## Integration Points
GEM pushbuf, EXEC jobs, VMA teardown, scheduler completion, and BO reservation synchronization use these fences. TTM/GEM code stores them in BO and VMA reservation state.

## Risks
The channel pointer is RCU-protected because fences can outlive channels. Backend callbacks must maintain monotonically increasing sequence reads and must not access freed channel state after context deletion.

## Test/Build Signals
Build signals include generation fence objects linking against these prototypes. Runtime signals are correct fence completion, no RCU/use-after-free warnings on channel teardown, and working uevent or legacy wait paths.
