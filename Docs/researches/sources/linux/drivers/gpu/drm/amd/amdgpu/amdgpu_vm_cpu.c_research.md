# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_vm_cpu.c

## Purpose
`amdgpu_vm_cpu.c` implements the CPU backend for AMDGPU page table updates. It maps page-directory/page-table BOs into CPU address space, writes PTE/PDE entries directly, waits for required synchronization, and flushes HDP so GPU hardware observes CPU-written updates.

## Important APIs/Data Structures
- `amdgpu_vm_cpu_funcs` exports the backend through `struct amdgpu_vm_update_funcs`.
- `amdgpu_vm_cpu_map_table()` marks a VM BO CPU-access-required and kmaps it.
- `amdgpu_vm_cpu_prepare()` waits on an optional `amdgpu_sync`.
- `amdgpu_vm_cpu_update()` writes entries with `amdgpu_gmc_set_pte_pde`.
- `amdgpu_vm_cpu_commit()` increments `vm->tlb_seq` when needed, issues a memory barrier, and flushes HDP if reset locking allows it.

## Control Flow
When selected by `vm->update_funcs`, new or validated VM table BOs are kmapped. Before updating, the backend waits for synchronization fences if supplied. Each update waits for kernel-use fences on the table BO's reservation object, computes the CPU pointer by adding `pe` to `amdgpu_bo_kptr`, traces the update, maps DMA pages with `amdgpu_vm_map_gart` when `pages_addr` is present, and writes `count` entries one by one. Commit bumps the TLB sequence for flush-required updates, orders CPU writes with `mb()`, and flushes HDP unless a reset is already holding the reset domain.

## Dependencies
The file depends on AMDGPU VM, object, reset-domain, and trace infrastructure plus dma-resv waiting. It relies on GMC's `amdgpu_gmc_set_pte_pde` encoding routine and HDP flushing through `amdgpu_device_flush_hdp`.

## Integration Points
This backend is selected in `amdgpu_vm_init` or `amdgpu_vm_make_compute` based on `vm_update_mode`, especially for large BAR systems and compute VMs. It is invoked by generic VM update paths in `amdgpu_vm.c` and page-table traversal in `amdgpu_vm_pt.c`.

## Risks
CPU updates require page table BOs to be CPU accessible and visible enough for HDP flushing; the main VM code warns when CPU updates are used without full VRAM visibility. Missing or failed kmap would break direct writes. Waiting on dma-resv with `MAX_SCHEDULE_TIMEOUT` can block indefinitely if a fence never signals. Skipping HDP flush during reset is intentional but depends on reset really flushing HDP.

## Test/Build Signals
Build signals are successful linkage of `amdgpu_vm_cpu_funcs` and GMC helpers. Runtime signals include CPU-update mode selection, successful `amdgpu_bo_kmap`, correct VM mapping updates on large BAR systems, TLB sequence increments, HDP flush activity, and absence of stale page table entries after CPU writes.
