# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_cs.h

## Purpose

This header defines the command-submission parser state shared by `amdgpu_cs.c` and related AMDGPU internals. It centralizes the in-kernel representation of userspace CS chunks, post-submission sync dependencies, gang jobs, BO reservations, user fences, and synchronization state.

## Important APIs and Data Structures

- `AMDGPU_CS_GANG_SIZE` bounds gang submissions to four scheduler entities/jobs.
- `struct amdgpu_cs_chunk` stores a copied userspace chunk ID, dword length, and kernel data pointer.
- `struct amdgpu_cs_post_dep` stores syncobj output state, optional fence-chain allocation, and timeline point.
- `struct amdgpu_cs_parser` is the main parser/submit context. It contains device/file/context pointers, copied chunks, scheduler entities, job pointers, gang leader metadata, `drm_exec`, BO list, MM notifier state, movement counters, user fence BO, post dependencies, and an `amdgpu_sync`.
- `amdgpu_cs_find_mapping()` resolves a GPU VA to a reserved BO and VM mapping during IB patching.

## Control Flow

The header itself has no executable flow. Its parser structure is initialized by `amdgpu_cs_parser_init()`, filled across CS pass 1/pass 2, used during BO and VM handling, consumed during scheduler submission, and released by parser cleanup.

## Dependencies

It includes Linux wound-wait mutex definitions, DRM exec, and AMDGPU job, BO-list, and ring headers. It forward-declares `struct amdgpu_bo_va_mapping` and relies on surrounding AMDGPU headers for device, context, BO, sync, and file-private types.

## Integration Points

- Used by the command submission ioctl implementation.
- Shared with ring parsers that need `amdgpu_cs_find_mapping()` and parser context.
- Ties together DRM scheduler jobs, AMDGPU VM, BO lists, syncobjs, and reservation locking.

## Risks

- Adding fields to `struct amdgpu_cs_parser` can affect cleanup requirements; every owned pointer needs success and error-path release.
- Gang-size assumptions are fixed-size array based, so new submission modes must respect `AMDGPU_CS_GANG_SIZE`.
- Parser state contains both borrowed and owned references; misuse can cause leaks, double puts, or use-after-free.

## Test and Build Signals

- Build failures surface quickly when scheduler, BO list, or ring interfaces drift.
- Runtime validation is indirect through `amdgpu_cs_ioctl()` and ring parser paths.
- Error-injection tests should confirm parser cleanup handles partially initialized chunks, jobs, BO lists, syncobjs, and user fences.
