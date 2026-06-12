# Research: sources/linux/drivers/gpu/drm/lima/lima_vm.h

## Purpose
Declares Lima VM constants, page-table layout, VM page storage, VM object state, and public mapping/lifetime APIs.

## Important APIs/Data Structures
Defines 4 KiB page constants, page table bundle geometry (`LIMA_VM_NUM_PT_PER_BT_SHIFT`, `LIMA_VM_NUM_BT`), reserved VA window constants, `struct lima_vm_page`, and `struct lima_vm` with lock, kref, DRM MM allocator, device pointer, page directory, and bundled page tables.

## Control Flow
Inline control flow is limited to `lima_vm_get()` and `lima_vm_put()`, which wrap kref operations and call `lima_vm_release()` on final put. Other control flow is implemented in `lima_vm.c`.

## Dependencies
Depends on DRM MM and kernel kref APIs. It forward declares `struct lima_device`; BO types are expected from includers using the function prototypes.

## Integration Points
Included by scheduler, GEM, MMU, and VM implementation code. Its constants define the address translation contract between CPU-built tables and Mali MMU register programming.

## Risks
Changing the layout constants without matching hardware page-table expectations would corrupt GPU address translation. VM users must balance `lima_vm_get()` and `lima_vm_put()` and must not call BO APIs without valid BO mappings.

## Test/Build Signals
Compile-time signal is inclusion across Lima VM users. Runtime signals are correct VM refcounting, no use-after-free on scheduled jobs, and successful mapping of reserved DLBU and BO pages.
