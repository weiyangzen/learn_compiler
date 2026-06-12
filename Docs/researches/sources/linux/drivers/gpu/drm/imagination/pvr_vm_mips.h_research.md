# Research: sources/linux/drivers/gpu/drm/imagination/pvr_vm_mips.h

## Purpose
This header declares the MIPS-specific PowerVR firmware VM helpers.

## Important APIs/Data Structures
- `pvr_vm_mips_init()` and `pvr_vm_mips_fini()` manage the firmware page table lifetime.
- `pvr_vm_mips_map()` and `pvr_vm_mips_unmap()` map or unmap firmware objects in the MIPS address space.
- Forward declarations for `struct pvr_device` and `struct pvr_fw_object` keep dependencies narrow.

## Control Flow
MIPS firmware setup calls init before firmware objects need mapping, maps objects as they are allocated, unmaps them before destruction, and calls fini during firmware/device teardown.

## Dependencies
- Implemented by `pvr_vm_mips.c`.
- Consumers must include full definitions for device and firmware objects where they access fields.

## Integration Points
- Bridges generic firmware object management with MIPS-specific page-table handling.
- Used only for devices whose firmware processor is MIPS.

## Risks
- Calling map before init leaves processor data unset.
- Calling fini while firmware objects remain mapped can leave stale firmware translations.

## Test/Build Signals
- Compile/link errors catch missing implementation or prototype drift.
- Runtime validation is through firmware object mapping and firmware execution.
