# Research: sources/linux/drivers/gpu/drm/xe/xe_hw_fence.h

## Purpose
`xe_hw_fence.h` declares the hardware fence API and the initial sequence number used to exercise wraparound behavior.

## Important APIs/Data Structures
- `XE_FENCE_INITIAL_SEQNO` is `-127`, intentionally causing early seqno wrap testing.
- Module APIs initialize and tear down the hardware fence slab cache.
- IRQ APIs initialize, finish, and schedule a fence IRQ backend.
- Context APIs initialize/finish a fence context.
- Allocation APIs allocate/free an uninitialized fence and initialize it with a context and seqno map.

## Control Flow
- Driver/module setup calls module init before fence allocation.
- Engine class or GT setup initializes `xe_hw_fence_irq` and fence contexts.
- Job submission paths allocate and initialize fences, then DMA fence signaling uses IRQ work when hardware updates seqnos.
- Teardown finishes IRQ contexts and exits the module cache.

## Dependencies
- Includes `xe_hw_fence_types.h`.
- Uses `struct iosys_map` through the included types and function prototype.

## Integration Points
- Included by hardware engine IRQ code and scheduler/job code that creates hardware fences.
- The initial seqno constant influences all fence contexts created through this API.

## Risks
- Callers must not call `xe_hw_fence_free` on initialized fences owned by DMA fence refcounting.
- The seqno map passed to init must remain valid for the fence lifetime.
- IRQ finish must happen only when no new signaling can be queued.

## Test/Build Signals
- Build validation is prototype consistency with `xe_hw_fence.c`.
- Runtime validation includes fence allocation/init, IRQ-driven signaling, and clean teardown without pending fences.
