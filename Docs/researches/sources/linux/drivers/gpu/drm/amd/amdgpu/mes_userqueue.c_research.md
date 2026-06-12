# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/mes_userqueue.c

## Purpose
This file implements user-mode queue operations backed by the MES scheduler. It creates MQDs and firmware context objects for user queues, validates user-provided queue metadata, maps/unmaps queues through MES, detects and resets hung queues, and provides preempt/restore operations for queue gangs.

## Important APIs/data structures
The exported function table is `userq_mes_funcs`, a `const struct amdgpu_userq_funcs`. It wires `mqd_create`, `mqd_destroy`, `map`, `unmap`, `detect_and_reset`, `preempt`, and `restore`. Important local objects include `amdgpu_usermode_queue`, `amdgpu_userq_mgr`, `amdgpu_userq_obj`, `amdgpu_mqd_prop`, MES input structs such as `mes_add_queue_input` and `mes_remove_queue_input`, and user ABI MQD structures for compute, graphics, and SDMA queues.

## Control flow
`mes_userq_mqd_create` allocates an MQD BO, builds `amdgpu_mqd_prop` from the user request, validates queue-type-specific user MQD payloads and required VAs, initializes the MQD through the hardware MQD default callback, allocates process/gang firmware context space, and pins/binds the write-pointer BO into GART. `mes_userq_map` packages process, gang, MQD, WPTR, doorbell, page-table, and priority information into `mes_add_queue_input` and calls MES `add_hw_queue` under the MES lock. `mes_userq_unmap` removes the queue by doorbell and gang context. `mes_userq_detect_and_reset` asks MES for hung doorbells, marks matching user queues hung, forces fence completion, emits a DRM wedged event, and resumes MES scheduling if any queue was found. `preempt` suspends a gang and polls a writeback fence; `restore` resumes a preempted gang unless it is hung.

## Dependencies
Dependencies include DRM exec locking, AMDGPU core/GFX/userq helpers, `amdgpu_userq_fence`, the MES function table in `adev->mes.funcs`, BO/VM mapping helpers, GART binding, doorbell xarray state, and queue-type MQD initialization supplied by `adev->mqds`.

## Integration points
The file bridges the DRM userqueue ABI to MES firmware packets. It integrates with VM page-directory locking and VA validation, BO lifetime/pinning, userq fence driver completion, MES locking, hardware MQD initialization, GPU reset counters, DRM wedged events, and KFD-like queue priorities through `convert_to_mes_priority`.

## Risks
The write-pointer BO is pinned with a TODO noting that an eviction fence should replace pinning. Error paths must keep MQD, context, WPTR, and property allocations balanced; `mes_userq_mqd_destroy` currently destroys context and MQD and frees props, but the WPTR pinned/ref object lifetime depends on other userq cleanup paths. Queue-type branches validate different user MQD payloads, so ABI size mismatches or missing `get_gfx_shadow_info` fail queue creation. Hung queue handling assumes the MES returned DB array fits eight entries and maps directly to tracked doorbells.

## Test/build signals
Build signals include availability of userqueue ABI structs, MQD defaults, and MES input types. Runtime signals include successful user queue creation for compute/GFX/SDMA, valid VA checks for EOP/shadow/CSA addresses, successful MES add/remove calls, preempt fence completion within 2100 ms, and correct hung queue marking plus forced fence completion during reset tests.
