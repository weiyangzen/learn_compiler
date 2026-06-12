# Research: sources/linux/include/uapi/drm/lima_drm.h

## Purpose

`lima_drm.h` defines the DRM userspace ABI for the Lima driver supporting Arm Mali-400 and Mali-450 GPUs. It exposes device queries, GEM buffer allocation and metadata, GP/PP job submission, buffer waiting, and context lifecycle. The header is small but complete enough for a user-mode driver to discover GPU shape, create GPU-addressable buffers, build hardware frame structures, submit tasks, and synchronize with explicit DRM sync objects.

## Important APIs and Data Structures

Device identity is represented by `enum drm_lima_param_gpu_id` and `enum drm_lima_param`, queried through `struct drm_lima_get_param`. Queryable values include GPU ID, number of pixel processors, GP version, and PP version.

Buffer management uses `struct drm_lima_gem_create` to allocate a GEM buffer with size and flags, and `struct drm_lima_gem_info` to return the GPU virtual address and mmap offset. `LIMA_BO_FLAG_HEAP` marks heap buffers whose backup memory can grow when GP tasks fail for lack of heap memory.

Submission data structures are hardware-oriented. `struct drm_lima_gem_submit_bo` describes each BO handle and GPU read/write flags. `struct drm_lima_gp_frame`, `struct drm_lima_m400_pp_frame`, and `struct drm_lima_m450_pp_frame` encode register-frame payloads for GP and PP tasks. The Mali-450 frame differs by supporting DLBU-related fields and larger PLBU/fragment-stack arrays. `struct drm_lima_gem_submit` carries context ID, pipe (`LIMA_PIPE_GP` or `LIMA_PIPE_PP`), BO array pointer, frame pointer, frame size, explicit-fence flag, output syncobj handle, and two input syncobj handles.

Synchronization and context lifecycle use `struct drm_lima_gem_wait`, `struct drm_lima_ctx_create`, and `struct drm_lima_ctx_free`. Ioctl macros map seven commands: get param, GEM create/info/submit/wait, context create, and context free.

## Control Flow

A client queries GPU ID and processor counts, creates a context, allocates GEM buffers, queries their GPU VA and mmap offsets, builds GP or PP frame data, and submits work to the selected pipe. The submit references an array of BOs with per-buffer read/write access flags and points to a frame whose size must match the chosen GP or PP frame structure. If explicit sync is enabled, userspace supplies input syncobj handles and an output syncobj handle to observe completion. Otherwise buffer and submit synchronization rely on driver-managed implicit behavior plus `GEM_WAIT` when CPU access or external sequencing is needed.

Context teardown is explicit through `DRM_IOCTL_LIMA_CTX_FREE`. Buffer lifetime is handled by generic DRM GEM handle mechanisms outside this header.

## Dependencies

The header includes `drm.h` and relies on DRM GEM object handles, DRM sync objects, mmap offsets, and fixed-width UAPI integer types. The frame structures depend on Mali-400/Mali-450 hardware register layout expectations, but this header only packages the userspace ABI fields; command semantics are interpreted by the Lima kernel driver and GPU firmware/hardware path.

## Integration Points

Mesa's Lima Gallium driver is the likely primary consumer. It maps rendering command construction onto GP and PP frame payloads, uses GEM buffers for GPU-visible resources, and uses sync objects to connect GPU work with other DRM/KMS or rendering queues. The mmap offset returned by `GEM_INFO` integrates BOs with CPU-side mapping for resource upload/readback.

## Risks

The ABI is compact, so mistakes often involve wrong frame selection or size for Mali-400 versus Mali-450, incomplete BO residency arrays, or mismatched read/write flags. The `timeout_ns` comment contains a spelling error but semantically represents an absolute wait timeout. Heap BO behavior is special: the size is an upper bound for dynamic backup memory rather than simply fixed physical backing. The submit structure reserves only two input sync slots, so userspace that needs many dependencies must merge sync state before submission. Padding fields must be zero.

## Test and Build Signals

Build signals are successful inclusion in C and C++ userspace and stable ioctl encoding for all `DRM_IOCTL_LIMA_*` macros. Runtime tests should cover parameter queries, context create/free, normal and heap BO creation, GEM info VA and mmap offset retrieval, GP and PP submit paths, explicit-fence submit with input/output syncobjs, and `GEM_WAIT` timeout behavior. Negative tests should check invalid GPU pipe values, frame-size mismatches, nonzero padding, unsupported flags, invalid handles, and BO arrays missing buffers referenced by the frame.
