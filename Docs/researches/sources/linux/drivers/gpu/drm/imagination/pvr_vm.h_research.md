# Research: sources/linux/drivers/gpu/drm/imagination/pvr_vm.h

## Purpose
This header declares the PowerVR virtual memory context API used by IOCTL paths, GEM object code, firmware setup, and address validation.

## Important APIs/Data Structures
- Opaque `struct pvr_vm_context` forward declaration.
- Address validation: `pvr_device_addr_is_valid()` and `pvr_device_addr_and_size_are_valid()`.
- Lifecycle: `pvr_vm_create_context()`, `pvr_vm_context_get()`, `pvr_vm_context_put()`, lookup, and file teardown.
- Mapping: `pvr_vm_map()`, `pvr_vm_unmap_obj()`, `pvr_vm_unmap()`, and `pvr_vm_unmap_all()`.
- Query helpers for heap info, static data areas, heap containment, mapped GEM lookup, DMA reservation, page-table root, and firmware memory context.

## Control Flow
Callers create or look up a VM context, map GEM objects at device virtual addresses, unmap by object or address, query mapped objects or heap data as needed, and release references when finished.

## Dependencies
- `pvr_rogue_mmu_defs.h` for MMU constants.
- UAPI `pvr_drm.h` for query structs and heap definitions.
- Forward declarations for PowerVR device, file, GEM, firmware object, and DRM exec-related types.

## Integration Points
- IOCTL handlers expose VM context handles and heap/static-data queries to userspace.
- GEM and firmware code use page-table root and firmware memory-context accessors.
- MIPS and general MMU code rely on VM contexts for mapping ownership.

## Risks
- The context is opaque, so all lifetime and locking expectations are enforced by implementation rather than the type system.
- Callers must pair lookup/get with put and avoid using stale handles after file teardown.
- Mapping APIs require page-aligned addresses and sizes; callers should validate user input before invoking them.

## Test/Build Signals
- Compile-time coverage catches prototype mismatches.
- Runtime validation occurs through IOCTL map/unmap/query behavior.
