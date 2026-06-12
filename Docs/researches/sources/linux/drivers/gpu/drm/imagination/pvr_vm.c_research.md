# Research: sources/linux/drivers/gpu/drm/imagination/pvr_vm.c

## Purpose
This file implements PowerVR virtual memory contexts, GPU virtual-address mappings, heap/static-data UAPI queries, and lookup helpers on top of DRM GPUVM and the driver's MMU layer.

## Important APIs/Data Structures
- `struct pvr_vm_context`: owns a PowerVR device, MMU context, DRM GPUVM manager, VM lock, firmware memory-context object, reference count, and dummy GEM reservation object.
- `struct pvr_vm_gpuva`: wraps `drm_gpuva` mappings.
- `struct pvr_vm_bind_op`: per-map/unmap state including preallocated VA splits, GPUVM BO, GEM object, MMU operation context, address, size, and offset.
- Public APIs include `pvr_vm_create_context()`, `pvr_vm_map()`, `pvr_vm_unmap*()`, `pvr_vm_find_gem_object()`, heap query helpers, and VM reference/handle helpers.

## Control Flow
Context creation validates the device virtual address width, creates an MMU context, optionally creates a firmware memory-context object, initializes a dummy GEM reservation object, and initializes DRM GPUVM. Mapping validates heap membership, alignment, object bounds, obtains a GPUVM BO, pins object pages, creates an MMU op context, locks GPUVM/GEM objects via `drm_gpuvm_exec_lock()`, and delegates to DRM GPUVA state-machine callbacks. Those callbacks call `pvr_mmu_map()` or `pvr_mmu_unmap()` and then update GPUVA nodes. Unmap paths find existing GPUVA regions, split/remap as needed, and release objects. Context release destroys firmware memory context, unmaps all mappings, destroys MMU state, and drops the GPUVM.

## Dependencies
- PowerVR device, GEM, MMU, firmware interface, heap config, and driver UAPI helpers.
- DRM `drm_gpuvm`, `drm_exec`, GEM, and print helpers.
- Linux kref, mutex, overflow checks, and allocation helpers.

## Integration Points
- UAPI VM handles are stored in `pvr_file->vm_ctx_handles` and looked up through xarray helpers.
- GEM mapping APIs pin pages and share reservation through the VM dummy GEM for private BO synchronization.
- Firmware memory context stores the page-table root address for userspace VM contexts.
- Heap/static-data query helpers answer DRM device queries and restrict userspace mappings to valid heaps.

## Risks
- Address/size validation and overflow checks are central; any bypass can map outside GPU virtual address space or GEM bounds.
- GPUVA remap paths must keep MMU and GPUVM state synchronized when mappings split.
- Lock ordering across VM, GEM reservations, and DRM exec must remain consistent.
- The static data area table contains duplicated `.offset = 128` in one initializer, which is harmless in C only if accepted as override but is suspicious and worth build attention.

## Test/Build Signals
- Build checks integration with DRM GPUVM APIs and firmware structures.
- Runtime failures are reported as `-EINVAL`, `-ENOENT`, allocation errors, or MMU map/unmap errors.
- No dedicated unit tests are present in the listed files.
