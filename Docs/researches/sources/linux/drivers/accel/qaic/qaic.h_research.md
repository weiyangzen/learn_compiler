# Research: sources/linux/drivers/accel/qaic/qaic.h

## Purpose
`qaic.h` is the central internal header for the QAIC accelerator driver. It defines the driver’s major data structures, state enums, helper macros, and cross-module function prototypes for device control, DMA bridge channels, BO handling, resets, and sysfs.

## Important APIs/data structures
- Macros define DBC layout (`QAIC_DBC_BASE`, `QAIC_DBC_SIZE`, `QAIC_DBC_OFF()`), partition sentinel, and object-casting helpers.
- Enums model hardware family (`enum aic_families`), device state (`QAIC_OFFLINE`, `QAIC_BOOT`, `QAIC_ONLINE`), and DMA bridge channel state transitions (`enum dbc_states`).
- `struct qaic_user` tracks a logical user handle, DRM-device attachment, SRCU protection, and chunk ID generation.
- `struct dma_bridge_chan` captures queue memory, request IDs, DBC register base, locks, IRQ/polling state, release waitqueue, BO association lists, and SSR state.
- `struct qaic_device` is the driver-global core object: PCI device, MHI controller/channel handles, DBC array, workqueues, SRCU state, device/reset state, CRC helpers, bootlog/RAS/SSR resources, and DRM-device linkage.
- `struct qaic_drm_device` wraps the DRM accelerator device, logical partition identity, user list, and sysfs attribute storage.
- `struct qaic_bo` and `struct bo_slice` define QAIC buffer objects, DMA slicing metadata, transfer tracking, performance timestamps, and locking.
- Function prototypes span MHI callbacks, control channel management, DBC IRQ and state operations, GEM/BO ioctls, polling work, SSR hooks, and sysfs helpers.

## Control flow
- The header itself is declarative, but it outlines the driver’s architecture:
  MHI transports control/timesync/SSR traffic,
  DBCs move workload data,
  DRM file users own BOs and execution requests,
  and resets/SSR state transition devices and channels through the declared helper functions.
- The separation between `qaic_device`, `qaic_drm_device`, `qaic_user`, `dma_bridge_chan`, and `qaic_bo` shows that the driver coordinates physical-device state, logical partitions, per-open users, per-channel DMA queues, and per-buffer execution state simultaneously.

## Dependencies
- Pulls in kernel primitives for interrupts, refs, MHI, PCI, locks, SRCU, waitqueues, and workqueues.
- Pulls in DRM core and GEM types because multiple embedded structs depend on them directly.

## Integration points
- Every QAIC source file in the driver likely includes this header.
- `mhi_controller.c` uses the family enum and `qaic_device` definition for transport registration and callback cleanup.
- Control/data/SSR/sysfs/GEM modules all share the structures and function prototypes declared here.
- The DRM ioctl layer and DBC datapath meet in `qaic_bo`, `bo_slice`, and the DBC management prototypes.

## Risks
- This header is a high-fanout hub. Any structural change can ripple across most of the QAIC driver.
- The embedded synchronization primitives indicate complex concurrency: SRCU for device/user/channel lifetime, mutexes for queues and user lists, spinlocks for transfer lists, waitqueues for DBC release, and workqueues for polling/reset side work.
- Several comments describe subtle semantic contracts, such as SSR sentinel usage and DBC state transitions; violating them would produce cross-module bugs rather than local compile failures.
- The large prototype list exposes broad internal APIs without namespacing by subsystem, making accidental coupling easy.

## Test/build signals
- Build signal: successful compilation against this header is a strong indicator that the QAIC driver’s internal object model is still coherent.
- Validation should cover user open/close, BO creation and slicing, DBC assignment/release, control-channel cleanup on reset, SSR state transitions, and sysfs registration because all of those concepts are rooted here.
