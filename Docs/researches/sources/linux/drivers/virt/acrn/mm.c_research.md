# Research: sources/linux/drivers/virt/acrn/mm.c

## Purpose
Manages ACRN user-VM memory mappings by translating userspace memory or MMIO descriptions into hypervisor EPT memory-region operations. It supports adding/removing MMIO regions and mapping guest RAM backed by pinned userspace pages or PFNMAP VMAs.

## Important APIs/Data Structures
Important APIs are `acrn_mm_region_add()`, `acrn_mm_region_del()`, `acrn_vm_memseg_map()`, `acrn_vm_memseg_unmap()`, `acrn_vm_ram_map()`, and `acrn_vm_all_ram_unmap()`. It builds `struct vm_memory_region_op` and `struct vm_memory_region_batch` hypercall payloads and records pinned RAM in `struct vm_memory_mapping` entries stored on `struct acrn_vm`.

## Control Flow
MMIO map/unmap calls directly add or delete one region through `modify_region()` and `hcall_set_memory_regions()`. RAM mapping first validates arguments and page count. For `VM_PFNMAP` VMAs, it uses `follow_pfnmap_start()` to validate writability, reserved PFNs, and contiguity, then maps the whole range as write-back memory. Otherwise it pins user pages, vmaps them into service-VM kernel virtual space, stores the mapping for cleanup, coalesces compound pages into hypervisor region operations, and submits the batch.

## Dependencies
Uses memory-management APIs including mmap locks, VMA lookup, PFNMAP following, long-term GUP pinning, `vmap()`/`vunmap()`, compound page order, and ACRN memory-region hypercalls. Depends on ACRN UAPI memory attributes such as `ACRN_MEMMAP_RAM`, `ACRN_MEMMAP_MMIO`, `ACRN_MEM_TYPE_WB`, and access-right masks.

## Integration Points
VM creation initializes `regions_mapping_lock`; VM destruction calls `acrn_vm_all_ram_unmap()` after ioreq/irq/ioevent cleanup. Userspace memory map ioctls are expected to feed `struct acrn_vm_memmap` into these helpers. Hypervisor EPT state is changed only through `hcall_set_memory_regions()`.

## Risks
The mapping slot count is bounded by `ACRN_MEM_MAPPING_MAX`; exhaustion unwinds vmap and pins. Error paths must keep `regions_mapping_count`, pinned pages, and vmaps consistent. PFNMAP handling rejects refcounted non-reserved pages and non-contiguous PFNs, reducing unsafe passthrough but making behavior sensitive to VMA flags. `nr_pages = len >> PAGE_SHIFT` silently ignores sub-page trailing lengths if callers pass unaligned sizes.

## Test/Build Signals
Builds with ACRN memory support. Useful tests cover RAM mapping/unmapping, PFNMAP MMIO-like ranges, non-contiguous or non-writable mappings, mapping-slot exhaustion, failed hypercall unwind, and VM teardown freeing every pinned page and vmap.
