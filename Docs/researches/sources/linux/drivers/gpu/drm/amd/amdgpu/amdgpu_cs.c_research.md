# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_cs.c

## Purpose

This file implements AMDGPU command submission ioctls. It parses userspace CS chunks, resolves contexts and scheduler entities, builds one or more AMDGPU jobs, validates and reserves BOs, handles VM updates, syncs dependencies, submits jobs to DRM schedulers, returns fence sequence numbers, and supports fence wait/export ioctls.

## Important APIs and Data Structures

- `amdgpu_cs_ioctl()` is the main command submission entry point.
- `struct amdgpu_cs_parser` tracks the entire submission: device/file/context, chunks, jobs, gang submission state, BO reservation exec context, BO list, user fence BO, post dependencies, and sync object.
- Pass helpers include `amdgpu_cs_pass1()`, `amdgpu_cs_pass2()`, `amdgpu_cs_parser_bos()`, `amdgpu_cs_patch_jobs()`, `amdgpu_cs_vm_handling()`, `amdgpu_cs_sync_rings()`, and `amdgpu_cs_submit()`.
- Wait/export APIs include `amdgpu_cs_wait_ioctl()`, `amdgpu_cs_fence_to_handle_ioctl()`, and `amdgpu_cs_wait_fences_ioctl()`.
- `amdgpu_cs_find_mapping()` maps an IB GPU VA to a BO/VA mapping and verifies that the BO is reserved by the current submission.

## Control Flow

`amdgpu_cs_ioctl()` rejects submissions during RAS poison conditions or when acceleration is unavailable, initializes the parser, then executes the submission pipeline. Pass 1 copies chunk pointers/data from userspace, validates chunk types, creates BO lists, captures user fence BOs, selects scheduler entities, allocates jobs, and sets the gang leader. Pass 2 fills IB metadata, dependencies, syncobj waits/signals, and CP GFX shadow state.

BO parsing resolves or creates the BO list, handles userptr HMM page validation, reserves VM/page-directory/BO/user-fence objects through `drm_exec`, validates placements under memory-move throttling, allocates GART backing where needed, and attaches GDS/GWS/OA resources to jobs. Job patching maps IB BOs for firmware parsers or in-place patchers. VM handling clears freed mappings, updates PRT/CSA/BO mappings, handles moved BOs, updates PDEs, and records page-directory addresses. Sync handling waits for the previous fence slot in the context, imports reservation-object dependencies, pushes sync into each job, and adds explicit same-scheduler sync to the gang leader.

Submission arms jobs, wires gang dependencies, locks the notifier lock while checking userptr validity and adding DMA reservation fences, records the context fence sequence, signals post-dependencies, handles preamble-first state, frees job resources, pushes jobs to schedulers, moves VM/BOs to LRU tails, and unlocks. Cleanup releases sync objects, fences, contexts, BO lists, chunks, jobs, and user fence references on both success and failure.

## Dependencies

The file depends on DRM ioctl data structures from `amdgpu_drm.h`, DRM scheduler, DRM exec, DRM syncobj, dma-fence, sync_file, TTM, HMM/userptr helpers, AMDGPU VM, BO list, GEM, job, ring, sync, trace, RAS, and GMC subsystems.

## Integration Points

- Direct ioctl surface for userspace command submission and fence management.
- Consumes context management APIs from `amdgpu_ctx.c`.
- Uses BO list and VM state from file-private `struct amdgpu_fpriv`.
- Integrates with DRM syncobj/timeline sync and dma-buf reservation synchronization.
- Supplies job metadata consumed by rings, firmware parsers, schedulers, VMID management, coredump paths, and tracepoints.

## Risks

- The submission pipeline is highly order-dependent; moving validation, reservation, VM update, or sync steps can create races or GPU-visible stale mappings.
- Userptr invalidation uses HMM ranges plus the notifier lock; failures must return `-EAGAIN` only after releasing all locks and ranges.
- Gang submissions have scheduler and reserved-VMID restrictions, especially when concurrent VM flush is unavailable or SR-IOV VF mode is active.
- Post-dependency allocation must clean up partially initialized syncobjs/fence chains on errors.
- IB patching requires the IB BO to be part of the reserved CS set; otherwise userspace could submit invalid or unprotected memory.
- Memory movement throttling uses global accumulated time accounting and can affect performance or eviction behavior.
- The snapshot contains duplicated cases/returns in a few locations, which are build or review signals to compare with the canonical source before functional changes.

## Test and Build Signals

- Compile coverage must include the AMDGPU ioctl ABI, scheduler, HMM, syncobj, and TTM APIs.
- Runtime tests should cover simple IB submit, multi-IB and gang submit, invalid chunk rejection, user fences, BO-list handle and inline BO-list paths, userptr invalidation retry, VM updates, CP GFX shadow chunks, syncobj timeline waits/signals, and fence waits/exports.
- GPU reset and RAS injection should verify `-ECANCELED`, `-EHWPOISON`, guilty context handling, and coredump/fence consistency.
- Tracepoints `amdgpu_cs` and `amdgpu_cs_ioctl`, DRM debug logs, and fence wait statuses are primary diagnostic signals.
