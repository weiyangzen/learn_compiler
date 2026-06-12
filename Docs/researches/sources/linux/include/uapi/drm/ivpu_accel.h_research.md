# Research: sources/linux/include/uapi/drm/ivpu_accel.h

## Purpose

`ivpu_accel.h` defines the userspace ABI for Intel VPU/NPU acceleration devices exposed through DRM. It describes context-scoped parameters, GEM buffer creation and query, command submission, buffer waiting, metric streaming, explicit command queues, and user-pointer-backed buffer creation. The header is the contract used by user-mode inference runtimes to allocate VPU-visible memory, submit command buffers, inspect device capabilities, and collect profiling data.

## Important APIs and Data Structures

The ioctl command IDs run from `DRM_IVPU_GET_PARAM` through `DRM_IVPU_BO_CREATE_FROM_USERPTR`, with `DRM_IOCTL_IVPU_*` macros mapping each command to its argument structure. `struct drm_ivpu_param` is the central query/set object; its `param`, `index`, and `value` fields cover device ID, revision, platform type, clock, context count, context base address, current context ID, firmware API version, engine heartbeat, inference IDs, tile config, SKU, capabilities, and preemption buffer size.

Buffer APIs are based on GEM handles and VPU virtual addresses. `struct drm_ivpu_bo_create` creates SHMEM-backed buffers and returns a handle plus `vpu_addr`. `struct drm_ivpu_bo_create_from_userptr` maps page-aligned userspace memory into a GEM object. `struct drm_ivpu_bo_info` returns flags, VPU address, mmap offset, and aligned object size. Buffer flags distinguish high memory, mappability, DMA memory range, read-only access, and host cache mode (`CACHED`, `UNCACHED`, `WC`).

Submission APIs include `struct drm_ivpu_submit` for implicit command queues and `struct drm_ivpu_cmdq_submit` for explicit command queues. Both carry a user pointer to an array of GEM handles, a buffer count, and a command offset into the first buffer. `drm_ivpu_submit` selects an engine and priority; `drm_ivpu_cmdq_submit` selects a command queue ID and preemption buffer index. `struct drm_ivpu_bo_wait` waits for a BO to become inactive and returns job status for command buffers.

Metric streaming uses `struct drm_ivpu_metric_streamer_start`, `drm_ivpu_metric_streamer_stop`, and `drm_ivpu_metric_streamer_get_data` to start collection, stop collection, and copy sampled metric data. Explicit command queues use `struct drm_ivpu_cmdq_create` and `drm_ivpu_cmdq_destroy`; `DRM_IVPU_CMDQ_FLAG_TURBO` enables low-latency/high-power queue behavior.

## Control Flow

A typical client first opens the DRM node, receiving a private VPU context, then queries immutable parameters and capabilities. It creates one or more BOs, usually making the first submitted BO the command buffer and listing all referenced BO handles in `buffers_ptr`. For implicit submission, userspace calls `DRM_IOCTL_IVPU_SUBMIT` with engine and priority. For explicit queues, userspace checks `DRM_IVPU_CAP_MANAGE_CMDQ`, creates a command queue, submits work by `cmdq_id`, optionally includes a preemption buffer, and later destroys the queue.

Completion is observed by calling `DRM_IOCTL_IVPU_BO_WAIT` on the relevant command buffer or data buffer. Profiling flow checks `DRM_IVPU_CAP_METRIC_STREAMER`, starts the metric streamer with a group mask and sampling cadence, periodically gets ready data into a user buffer, and stops streaming when finished. User-pointer-backed BOs require page-aligned address and size and capability support.

## Dependencies

The header includes `drm.h` for ioctl encoding and UAPI integer types. It depends conceptually on DRM GEM handles, mmap offsets on DRM device nodes, kernel-managed VPU contexts created on `open()`, VPU firmware API versioning, hardware engines, and optional metric-streamer and command-queue capabilities. User-pointer creation depends on kernel pinning/import validation of user memory.

## Integration Points

This ABI integrates with user-mode neural-network inference runtimes and profiling tools. Device metadata and firmware API queries let runtimes select command formats and feature paths. GEM buffers are the bridge between host memory and VPU virtual addresses; mmap offsets integrate with normal process address spaces for CPU access. Command queues expose scheduling and priority integration, while `UNIQUE_INFERENCE_ID` and metric streamer APIs connect to telemetry and profiling workflows.

## Risks

The largest ABI risks are alignment and lifetime errors. User pointers and sizes must be page-aligned for userptr BOs; command offsets must be 8-byte aligned; reserved fields and flags must be zero unless documented. Submissions require the first BO to be the command buffer and the remaining BO list to cover all command references, so incomplete residency lists can fail or produce device faults. Deprecated context-priority and copy-engine constants remain present for compatibility and should not be treated as new design guidance. Metric collection can lose data if userspace reads much later than `read_period_samples` implies. Turbo queues increase power use and may affect scheduling expectations.

## Test and Build Signals

Build signals are successful compilation of C and C++ userspace code including the header and stable ioctl number generation from `DRM_IOCTL_IVPU_*`. Runtime smoke tests should cover parameter queries, capability bit interpretation, BO create/info/mmap, userptr rejection and acceptance cases, submit plus wait status, explicit command queue create/submit/destroy when supported, and metric streamer start/get-data/stop. Negative tests should verify rejection of unsupported flags, nonzero reserved fields, unaligned user pointers, unaligned command offsets, and queue or BO handles with invalid lifetimes.
