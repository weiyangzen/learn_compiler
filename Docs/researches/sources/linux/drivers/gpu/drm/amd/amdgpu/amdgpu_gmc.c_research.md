# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_gmc.c

## Purpose
`amdgpu_gmc.c` implements common GPU memory controller helpers: page-directory/PTE address handling, VRAM/GART/AGP aperture placement, retry fault filtering, VM fault recovery dispatch, GMC RAS setup, VM invalidation engine allocation, TLB flush paths, firmware register wait helpers, TMZ and no-retry policy, VGA reservation setup, VMID0 PDB0 setup, VRAM sanity checks, memory partition sysfs, NPS memory-range discovery, and VRAM information queries.

## Important APIs/Data Structures
- Address/table helpers: `amdgpu_gmc_pdb0_alloc`, `amdgpu_gmc_get_pde_for_bo`, `amdgpu_gmc_pd_addr`, `amdgpu_gmc_set_pte_pde`, `amdgpu_gmc_agp_addr`, `amdgpu_gmc_vram_mc2pa`, and `amdgpu_gmc_vram_pa`.
- Aperture placement: `amdgpu_gmc_vram_location`, `amdgpu_gmc_sysvm_location`, `amdgpu_gmc_gart_location`, `amdgpu_gmc_agp_location`, and `amdgpu_gmc_set_agp_default`.
- Fault paths: `amdgpu_gmc_filter_faults`, `amdgpu_gmc_filter_faults_remove`, and `amdgpu_gmc_handle_retry_fault`.
- Invalidation paths: `amdgpu_gmc_allocate_vm_inv_eng`, `amdgpu_gmc_flush_gpu_tlb`, `amdgpu_gmc_flush_gpu_tlb_pasid`, and `amdgpu_gmc_fw_reg_write_reg_wait`.
- Partition/sysfs helpers: `amdgpu_gmc_sysfs_init`, `amdgpu_gmc_get_nps_memranges`, `amdgpu_gmc_prepare_nps_mode_change`, and `amdgpu_gmc_init_mem_ranges`.

## Control Flow
Initialization calculates MC-visible apertures and reserves unsafe VGA/pre-OS regions. If PDB0 is enabled, a contiguous VRAM BO is allocated, pinned, mapped, and filled with PDE/PTE entries mapping XGMI VRAM and GART. VM invalidation engines are assigned per ring while reserving engines used by MES, uni-MES, or UMSCH. TLB flushes either call ASIC MMIO/PASID callbacks directly under the reset-domain read lock or emit a small SDMA/KIQ job when workarounds require in-engine invalidation.

Retry fault handling first filters duplicate/stale faults with a timestamped ring/hash structure, delegates primary IH entries to a software ring when needed, then calls `amdgpu_vm_handle_fault` and acknowledges retry CAM doorbells. Memory partition sysfs parses NPS strings, stores requested modes on the device or XGMI hive, and later asks PSP/XGMI to perform mode changes during unload/reload flows.

## Dependencies
The file includes `amdgpu.h`, `amdgpu_gmc.h`, `amdgpu_ras.h`, `amdgpu_reset.h`, `amdgpu_xgmi.h`, `amdgpu_atomfirmware.h`, DRM driver headers, and TTM TT headers. It depends on BO creation/pinning/mapping, VM update helpers, ring/job/fence infrastructure, IH timestamp helpers, RAS blocks, PSP memory partition calls, ACPI NUMA discovery, Atom firmware parsers, and hypervisor checks.

## Integration Points
GMC integrates with VM manager page tables, GART BOs, XGMI hive topology, KIQ/MES register writes, SDMA workaround jobs, IH fault delivery, TTM/BO memory placement, RAS sub-blocks for UMC/MMHUB/HDP/MCA/XGMI, sysfs device files, PSP partition requests, and Atom firmware VRAM metadata.

## Risks
Aperture placement must avoid the GPU virtual address hole and align GART/AGP boundaries for engines that dislike 4GB crossings. Duplicate fault filtering uses 48-bit timestamps and compact hash/ring state; wraparound or expiry mistakes can hide real retry faults. TLB flush paths must not block during GPU reset. Memory partition range discovery validates overlaps and range counts but still has fallback behavior, so incorrect discovery can produce mismatched NUMA/NPS views. PDB0 setup assumes aligned GART page-table addresses and correct XGMI segment sizing.

## Test/Build Signals
Build signals include availability of RAS, XGMI, PSP, ACPI, Atom firmware, TTM, and platform hypervisor APIs. Runtime signals include aperture log messages, successful BO allocation for PDB0 and VRAM checking, VM invalidation engine assignment logs, TLB flush fence completion or timeouts, sysfs creation of memory partition files, NPS range validation warnings, and recoverable VM fault behavior.
