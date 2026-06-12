# Research: sources/linux/drivers/gpu/drm/etnaviv/etnaviv_gem_submit.c

## Purpose
`etnaviv_gem_submit.c` implements the Etnaviv DRM GEM submit ioctl. It copies userspace command streams, validates submit arguments, resolves GEM buffer handles, pins buffer mappings into the active MMU context, applies relocations, validates perfmon requests, wires synchronization fences, and hands the job to the DRM GPU scheduler.

## Important APIs/Data Structures
Key entry point: `etnaviv_ioctl_gem_submit()`. Internal helpers include `submit_create()`, `submit_lookup_objects()`, `submit_lock_objects()`, `submit_fence_sync()`, `submit_pin_objects()`, `submit_reloc()`, `submit_perfmon_validate()`, and `submit_cleanup()`. The central object is `struct etnaviv_gem_submit`, with BO records, command buffer, scheduler job, MMU context references, output fence, and perfmon request array.

## Control Flow
The ioctl validates pipe, stream alignment, exec state, flags, softpin compatibility, and size limits. It copies BO, reloc, PMR, and stream arrays from userspace, optionally reserves an output fence fd, initializes a scheduler job, looks up BO handles under `file->table_lock`, validates the command stream on non-MMUv2, imports an input fence if requested, pins BO mappings, applies relocations, validates PMRs, copies the stream into a kernel command buffer, reserves/attaches implicit dependencies under ww mutexes, pushes the scheduler job, and returns fence identifiers.

## Dependencies
This file depends on DRM GEM, dma-resv, sync_file, DRM scheduler, Etnaviv command-buffer allocation, GEM mapping helpers, MMU context lifetime, perfmon validation, and scheduler submission.

## Integration Points
It is the userspace UAPI bridge for rendering work. Successful jobs enter `etnaviv_sched_push_job()`, later run through `etnaviv_gpu_submit()`, and signal fences stored in `gpu->user_fences`.

## Risks
Correctness depends on balanced BO refs, mapping refs, ww locks, and scheduler job cleanup. Softpin and relocation modes are mutually exclusive. PMR offsets are userspace-visible and must avoid sequence slot zero. The researched source contains duplicated lines in `submit_reloc()` and an error-path duplicated `goto`, which would be compile or review signals in this subset.

## Test/Build Signals
Build coverage should compile this file with Etnaviv DRM enabled and exercise ioctl prototypes from `drm_etnaviv_gem_submit`. Runtime signals include submit success, fence fd creation, implicit-sync behavior, rejected invalid BO/reloc/PMR arguments, and scheduler cleanup on late output-fence allocation failure.
