# Research: sources/linux/arch/powerpc/kvm/book3s_hv_uvmem.c

## Purpose
This file implements secure-guest memory management for Book3S HV KVM on Ultravisor-enabled POWER systems. Its job is to track guest GFNs as normal, shared, or secure; allocate device-private PFNs representing secure memory; register KVM memslots with the Ultravisor; and service secure page-in/page-out transitions initiated either by guest hcalls or by host faults on secure pages.

## Important APIs/Data Structures
- Guest lifecycle entry points:
  - `kvmppc_h_svm_init_start()`
  - `kvmppc_h_svm_init_done()`
  - `kvmppc_h_svm_init_abort()`
  - `kvmppc_h_svm_page_in()`
  - `kvmppc_h_svm_page_out()`
  - `kvmppc_send_page_to_uv()`
- Memslot and GFN tracking:
  - `struct kvmppc_uvmem_slot`: per-memslot array of PFN state/flags.
  - `struct kvmppc_uvmem_page_pvt`: device-page metadata linking a secure PFN back to `kvm` and `gpa`.
  - Global device-private pool state: `kvmppc_uvmem_pgmap`, `kvmppc_uvmem_bitmap`, `kvmppc_uvmem_bitmap_lock`.
- Core helpers:
  - `kvmppc_uvmem_slot_init()/slot_free()`
  - `kvmppc_gfn_secure_uvmem_pfn()`, `kvmppc_gfn_secure_mem_pfn()`, `kvmppc_gfn_shared()`, `kvmppc_gfn_remove()`
  - `kvmppc_svm_page_in()` and `__kvmppc_svm_page_out()`
  - `kvmppc_uvmem_drop_pages()`
  - `kvmppc_uvmem_migrate_to_ram()` and `kvmppc_uvmem_folio_free()` via `dev_pagemap_ops`

## Control Flow
- Secure-guest initialization:
  - `kvmppc_h_svm_init_start()` verifies secure-memory support, radix mode, and `svm_enabled`, then registers every memslot with UV and disables KSM merging on the backing VMAs.
  - `kvmppc_h_svm_init_done()` walks every memslot and converts any remaining non-transitioned GFNs into secure device-backed PFNs with `kvmppc_uv_migrate_mem_slot()`.
  - `kvmppc_h_svm_init_abort()` drops secure/shared tracking, pages secure memory back out, and terminates the UV secure VM.
- Page migration into secure memory:
  - `kvmppc_h_svm_page_in()` validates state and page size, resolves the HVA/VMA, and calls `kvmppc_svm_page_in()`.
  - `kvmppc_svm_page_in()` uses `migrate_vma_*` to replace a system page with a device-private page from `kvmppc_uvmem_get_page()`, optionally issuing `uv_page_in()` first.
- Page migration out of secure memory:
  - `kvmppc_h_svm_page_out()` or the fault callback `kvmppc_uvmem_migrate_to_ram()` ultimately reach `__kvmppc_svm_page_out()`.
  - That path allocates a normal page, issues `uv_page_out()` unless told to skip it, and migrates the device-private mapping back to RAM.
  - `kvmppc_uvmem_folio_free()` returns the device PFN to the bitmap and updates the guest GFN state to either removed or secure-backed-by-normal-memory.
- Shared-page handling:
  - `kvmppc_share_page()` handles `H_PAGE_IN_SHARED` by converting secure pages into host-visible mappings while keeping GFN state marked shared.
- Init/free of the global pool:
  - `kvmppc_uvmem_init()` discovers secure-memory size from firmware, reserves a memory range, maps it as `MEMORY_DEVICE_PRIVATE`, and allocates the PFN bitmap.
  - `kvmppc_uvmem_free()` tears down the devmap and bitmap.

## Dependencies
- Heavy dependence on Linux MM migration and device-private memory infrastructure:
  - `migrate_vma_setup/pages/finalize`
  - `dev_pagemap` and `dev_pagemap_ops`
  - `memremap_pages()`, `memunmap_pages()`
- Depends on KVM memslot/HVA helpers and `kvm->srcu`, `kvm->mm`, `kvm->arch.uvmem_lock`.
- Uses Ultravisor APIs from `<asm/ultravisor.h>`:
  - `uv_register_mem_slot()`, `uv_unregister_mem_slot()`
  - `uv_page_in()`, `uv_page_out()`, `uv_svm_terminate()`
- Uses OF/device tree parsing to discover secure-memory capacity.

## Integration Points
- Integrates with the Book3S HV secure-guest hcall surface through the `H_SVM_*` hypercalls.
- Hooks into host page-fault handling by exposing `migrate_to_ram` in `kvmppc_uvmem_ops`; a host access to a secure page turns into a UV page-out.
- Couples memslot lifecycle to UV registration through `kvmppc_uvmem_memslot_create()` and `kvmppc_uvmem_memslot_delete()`.
- Interacts with KSM by toggling mergeability of the QEMU-backed VMAs while a memslot participates in secure memory.

## Risks
- The implementation assumes `PAGE_SHIFT` granularity throughout; the comments explicitly say non-64K secure page sizes are unsupported and will fail.
- `kvm->arch.uvmem_lock` serializes many page transitions, including fault-time page-out, so scale under heavy secure-memory churn is intentionally limited.
- Rollback in `kvmppc_h_svm_init_start()` deserves scrutiny: the cleanup loop iterates `m` but calls `__kvmppc_uvmem_memslot_delete(kvm, memslot)`, which looks like it may not unwind the already-created slots correctly.
- State is split between memslot PFN flags, devmap page-private metadata, UV state, and host VMA mappings; mismatches here can leak secure pages or leave host mappings inconsistent.
- Several failure paths collapse to generic `H_PARAMETER` or `H_STATE`, so debugging guest-visible failures may require tracing the migration and UV call layers.

## Test/Build Signals
- Build/use is gated by Book3S HV secure-guest support and by firmware exporting secure-memory capability.
- The file emits runtime `pr_info()`/`pr_err()` signals for major state changes and failures, including secure-memory size discovery and migration failures.
- Correctness signals come from successful secure guest transitions, memslot registration, UV page-in/page-out behavior, and the absence of SIGBUS from the `migrate_to_ram` fault path.
