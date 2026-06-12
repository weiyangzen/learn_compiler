# Research: sources/linux/drivers/s390/cio/vfio_ccw_cp.h

## Purpose
`vfio_ccw_cp.h` declares the channel-program translation interface used by vfio-ccw. It exposes the maximum supported CCW chain length, the per-device channel-program state, and helper APIs for initialization, translation, ORB access, completion status remapping, and IOVA pin checks.

## Important APIs/Data Structures
`CCWCHAIN_LEN_MAX` limits copied CCWs to 256. `struct channel_program` holds the translated chain list, active ORB copy, initialization flag, and reusable guest CCW staging buffer `guest_cp`. Public functions are `cp_init()`, `cp_free()`, `cp_prefetch()`, `cp_get_orb()`, `cp_update_scsw()`, and `cp_iova_pinned()`.

## Control Flow
Callers allocate and own a `struct channel_program`, including the `guest_cp` staging allocation done by vfio-ccw device setup. A start-I/O path calls `cp_init()` with a guest ORB, then `cp_prefetch()` to pin and rewrite addresses, then `cp_get_orb()` to obtain the host-runnable ORB. Completion and teardown paths call `cp_update_scsw()` and `cp_free()`.

## Dependencies
The header includes s390 channel and status definitions from `asm/cio.h`, `asm/scsw.h`, the local `orb.h`, and `vfio_ccw_trace.h`.

## Integration Points
`struct vfio_ccw_private` embeds `struct channel_program`, so the translation state is tied to one mediated vfio-ccw device. The FSM, interrupt worker, and VFIO DMA-unmap callback all interact through these declarations.

## Risks
The header documents only the top-level contract; callers must obey initialization ordering. Calling prefetch or ORB access on an uninitialized program returns errors or NULL in the implementation.

## Test/Build Signals
Successful compilation of the vfio-ccw objects validates the interface. Runtime signals are orderly start-I/O, completion, close/reset, and DMA invalidation behavior without stale `initialized` state.
