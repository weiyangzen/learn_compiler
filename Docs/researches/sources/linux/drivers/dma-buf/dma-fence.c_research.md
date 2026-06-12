# Research: sources/linux/drivers/dma-buf/dma-fence.c

## Purpose
Implements the core `dma_fence` synchronization primitive used across DMA-BUF and other kernel subsystems. It covers fence initialization, signaling, waiting, callbacks, status/error reporting, deadline hints, descriptive output, and lockdep-based signaling annotations.

## Important APIs/data structures
- Stub-fence support:
  - `dma_fence_get_stub()`
  - `dma_fence_allocate_private_stub()`
- Context allocator: `dma_fence_context_alloc()`
- Signaling annotation APIs:
  - `dma_fence_begin_signalling()`
  - `dma_fence_end_signalling()`
- Signaling/wait APIs:
  - `dma_fence_signal*()`
  - `dma_fence_wait_timeout()`
  - `dma_fence_wait_any_timeout()`
  - `dma_fence_enable_sw_signaling()`
  - `dma_fence_add_callback()`
  - `dma_fence_remove_callback()`
  - `dma_fence_get_status()`
  - `dma_fence_set_deadline()`
- Initialization and description:
  - `dma_fence_init()`
  - `dma_fence_init64()`
  - `dma_fence_describe()`
  - `dma_fence_driver_name()`
  - `dma_fence_timeline_name()`

## Control flow
The file seeds a globally signaled stub fence at boot. New fences are initialized by `dma_fence_init()`/`dma_fence_init64()`, which set refcounting, ops, callback list, context/seqno, and either inline or external locking.

Signaling acquires the fence lock, atomically sets the signaled bit, optionally detaches ops for simple fences, moves the callback list aside, stamps the signal timestamp, emits tracepoints, and runs all callbacks. Higher-level wrappers add lockdep signaling annotations around this path.

Waiting first enables software signaling, then either delegates to a custom fence `wait` op or uses the default callback-based sleep loop. Callback registration similarly forces signaling enablement first and fails fast for already signaled fences.

Release warns and force-signals if a fence is destroyed with pending callbacks, then calls either a driver-provided release hook or the generic `kfree_rcu()` cleanup path.

## Dependencies
- `<linux/dma-fence.h>`, tracepoints, RCU, lockdep, scheduler primitives, and seq_file.
- Fence producers supply `struct dma_fence_ops` callbacks for driver/timeline names and optional signaling/wait/deadline/release behaviors.

## Integration points
- Foundation for DMA-BUF polling, reservation objects, sync-file, heaps, and many external driver subsystems.
- Exports tracepoints consumed by debugging and performance tooling.
- Lockdep signaling annotations tie into reservation-object lock hierarchy validation.

## Risks
- This is a cross-driver contract file; misuse by any producer can deadlock waiters or violate lifetime rules.
- Access to driver-owned fence metadata after signal relies on RCU discipline, and the comments make that contract explicit.
- Release-time forced signaling indicates refcounting/callback bugs and is intentionally noisy.
- `dma_fence_timeline_name()` returns `ops->get_driver_name()` in the unsignaled branch in this version, which is unusual enough to merit scrutiny when comparing behavior expectations.

## Test/build signals
- Build signal: always linked into the DMA-BUF core.
- Runtime signal: tracepoints exist for init, enable-signal, signal, wait, and destroy events.
- Test signal: directly exercised by `st-dma-fence.c` and indirectly by the chain/unwrap/resv selftests.
