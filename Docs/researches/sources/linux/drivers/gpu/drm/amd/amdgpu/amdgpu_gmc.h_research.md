# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_gmc.h

## Purpose
`amdgpu_gmc.h` declares the common GPU memory controller model and APIs. It defines VM address-hole constants, fault-filter storage, memory partition enums, VMHUB register layout, ASIC callback tables, memory range descriptors, GART placement policy, and the central `struct amdgpu_gmc` embedded in `amdgpu_device`.

## Important APIs/Data Structures
- `struct amdgpu_gmc_fault` stores retry-fault key/timestamp metadata for duplicate filtering.
- `struct amdgpu_vmhub_funcs` and `struct amdgpu_vmhub` describe VM hub registers and invalidate-request helpers.
- `struct amdgpu_gmc_funcs` is the ASIC-specific interface for TLB flushes, ring packet emission, PASID mapping, PRT, PDE/PTE flag handling, VBIOS FB size, DCC alignment, memory partition queries/requests, and reset-on-init checks.
- `struct amdgpu_mem_partition_info` and `struct amdgpu_gmc_memrange` model VRAM/NPS/NUMA ranges.
- `struct amdgpu_gmc` stores VRAM/GART/AGP apertures, firmware, VM fault IRQ, memory type/vendor, reset state, XGMI, RAS IRQs, PDB0 state, memory partitions, TLB flush quirks, and saved mode2 registers.

## Control Flow
The header routes common code through macros such as `amdgpu_gmc_emit_flush_gpu_tlb`, `amdgpu_gmc_get_vm_pde`, and `amdgpu_gmc_get_vbios_fb_size`. Inline helpers check full visible VRAM and sign-extend GPU addresses around the VM hole. Function declarations expose initialization, fault handling, TLB flushing, sysfs, memory partition, and VRAM information routines implemented in `amdgpu_gmc.c` or ASIC files.

## Dependencies
It includes Linux types plus `amdgpu_irq.h`, `amdgpu_xgmi.h`, and `amdgpu_ras.h`. The declarations rely on AMDGPU BO, VM, ring, firmware, IRQ, XGMI, RAS, and TTM types from surrounding driver headers.

## Integration Points
GMC state is consumed by VM management, GART, TTM placement, RAS, XGMI, IH fault processing, KIQ/MES TLB flush logic, sysfs memory partition controls, PSP partition requests, and Atom firmware VRAM discovery. VMHUB structs bridge memory-management code to generation-specific register programming.

## Risks
The address-hole macros depend on `adev->vm_manager.max_level`, so callers must use initialized VM manager state. Callback macros assume `gmc_funcs` members are valid. Changes to partition enum values affect sysfs strings, bitmasks, and NPS validation. The large `struct amdgpu_gmc` mixes runtime, firmware, reset, and saved-register state; initialization order and reset paths must preserve invariants.

## Test/Build Signals
Build signals include all referenced callback prototypes matching ASIC implementations. Runtime signals include correct aperture logs, VM fault IRQ operation, RAS registration, memory partition sysfs output, TLB flush behavior, and successful use of `amdgpu_gmc_vram_full_visible`/address helpers by memory-management code.
