# Research: sources/linux/include/uapi/drm/panfrost_drm.h

## Purpose

`panfrost_drm.h` defines the DRM userspace ABI for the Panfrost driver targeting Arm Mali Midgard/Bifrost-style job-manager GPUs. It covers job submission, buffer creation and mapping, device parameter discovery, BO offset lookup, unstable performance counters, memory-pressure advice, BO labels, job-manager contexts, explicit BO cache synchronization, BO metadata query, and coredump decoding structures.

## Important APIs and Data Structures

The ioctl IDs include submit, wait BO, create BO, mmap BO, get param, get BO offset, perfcnt enable/dump, madvise, set label, JM context create/destroy, sync BO, and query BO info. Stable ioctl macros are defined for most commands, while performance counter ioctls are documented as unstable and gated by an unsafe module parameter.

`struct drm_panfrost_submit` submits a render job descriptor by GPU address (`jc`), optional input syncobjs, optional output syncobj, BO handle array, job requirements, and a JM context handle. `PANFROST_JD_REQ_FS` and `PANFROST_JD_REQ_CYCLE_COUNT` describe job requirements.

Buffer APIs include `struct drm_panfrost_create_bo` with flags for no-exec, heap, and write-back mmap; `drm_panfrost_mmap_bo`; `drm_panfrost_get_bo_offset`; `drm_panfrost_madvise`; `drm_panfrost_set_label_bo`; `drm_panfrost_sync_bo` containing an array of `drm_panfrost_bo_sync_op`; and `drm_panfrost_query_bo_info` reporting creation flags plus imported-object state.

Device discovery uses `enum drm_panfrost_param`, covering GPU IDs, revision, present masks, feature registers, texture and job-slot features, core groups, TLS allocation, AFBC features, timestamps, allowed JM context priorities, and selected coherency. `enum drm_panfrost_gpu_coherency` encodes ACE Lite, ACE, and no coherency.

Coredump support is described by `panfrost_dump_object_header` and `panfrost_dump_registers`. JM contexts are created with `struct drm_panfrost_jm_ctx_create`, using low, medium, or privileged high priority, and destroyed with `drm_panfrost_jm_ctx_destroy`.

## Control Flow

Userspace queries GPU parameters, creates BOs, obtains GPU offsets and mmap offsets, builds a job descriptor in GPU-visible memory, then calls `SUBMIT` with a BO residency list and synchronization objects. The BO list must cover objects referenced by the job descriptor. Completion can be observed with the output syncobj or by waiting on a BO with `WAIT_BO`.

Clients that need non-default scheduling create a JM context with an allowed priority and pass its handle in submit. BO cache maintenance can be issued as a batch of sync operations when imported buffers or noncoherent mappings require explicit flush/invalidate. BO caches can use `MADVISE` to mark unused objects discardable and check retained state when recycling.

## Dependencies

The header includes `drm.h` and depends on DRM GEM handles, syncobj handles, mmap offsets, dma-buf import/export, GPU virtual addresses private to a DRM fd, Mali feature registers, job manager scheduling, and cache coherency integration with the SoC. Coredump structures integrate with userspace crash-decoding tools.

## Integration Points

Mesa Panfrost is the primary consumer. Device parameter queries drive feature selection, shader compiler limits, tiler behavior, and coherency policy. BO mmap and offset APIs integrate resource management with CPU upload/readback and GPU descriptors. Syncobjs integrate job completion with DRM-wide synchronization and compositors. Coredump records integrate with debugging tools that decode register state and BO maps after GPU hangs.

## Risks

Performance counter ioctls are explicitly unstable and should not be relied upon for production ABI. BO creation flags have constraints, such as `PANFROST_BO_WB_MMAP` being incompatible with heap BOs. GPU offset zero is avoided because hardware units treat zero specially, so userspace must not invent offsets. Imported BOs can require explicit cache synchronization. High JM context priority requires privilege. The destroy comment references `DRM_IOCTL_PANTHOR_JM_CTX_CREATE`, which appears to be a naming typo in this Panfrost header and should not be propagated into consumers. Padding and reserved fields must be zero.

## Test and Build Signals

Build signals include successful C/C++ inclusion and stable ioctl encoding for all `DRM_IOCTL_PANFROST_*` macros. Runtime tests should cover parameter discovery, BO create/mmap/get-offset/query-info, submit with syncobjs, wait BO timeout behavior, BO labels, JM context create/destroy at allowed priorities, madvise retained state, cache sync operations, and coredump parser compatibility. Negative tests should cover invalid flags, heap plus WB mmap conflict, nonzero padding, unsupported parameter IDs, insufficient BO lists, unprivileged high-priority context creation, and imported BO sync requirements.
