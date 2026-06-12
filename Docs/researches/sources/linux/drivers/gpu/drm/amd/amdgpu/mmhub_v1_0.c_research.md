# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v1_0.c

## Purpose

This file implements MMHUB 1.0 support for early SOC15-era AMDGPU devices. It programs MMHUB frame-buffer location, GART aperture, system aperture, L1 TLB, L2 cache, VMID contexts, invalidation ranges, identity aperture behavior, power/clock gating, and MMHUB RAS error counting.

## Important APIs/Data Structures

- `mmhub_v1_0_funcs` exports `struct amdgpu_mmhub_funcs` with GART, fault-default, clockgating, page-table, FB-location, and power-gating hooks.
- `mmhub_v1_0_ras` exports `struct amdgpu_mmhub_ras` with RAS hardware ops.
- `mmhub_v1_0_init()` fills `adev->vmhub[AMDGPU_MMHUB0(0)]` register offsets and register spacing.
- `mmhub_v1_0_ras_fields[]` maps MMHUB EDC counter fields to named SEC/DED subblocks, and `mmhub_v1_0_edc_cnt_regs[]` lists the counter registers.

## Control Flow

`mmhub_v1_0_gart_enable()` is the main bring-up sequence. It handles SR-IOV VF FB-location programming, then initializes GART aperture registers, system aperture/default/fault addresses, L1 TLB, L2 cache, system VMID0 context, identity aperture disablement, VMID1-15 context configuration, and invalidation address ranges. `mmhub_v1_0_gart_disable()` reverses the critical VM/L1/L2 enable bits.

Clockgating control routes through `mmhub_v1_0_set_clockgating()`, which applies medium-grain clock gating and light sleep for supported ASIC types. RAS query reads each EDC counter register, decodes matching fields, accumulates correctable and uncorrectable counts, and reset clears counters by reading them back.

## Dependencies

The implementation depends on AMDGPU core state (`adev->gmc`, `adev->vm_manager`, `adev->mem_scratch`, `adev->dummy_page_addr`, `adev->pg_flags`, `adev->cg_flags`), MMHUB 1.0 register offset/mask/default headers, SOC15 register access macros, `amdgpu_ras` helpers, SR-IOV helpers, and ASIC/APU identification.

## Integration Points

The MMHUB function table is consumed by GMC/MMHUB setup code. `setup_vm_pt_regs` is used by VM code to update per-VMID page table base registers. Fault-default toggling integrates with GPU VM fault policy. RAS hooks integrate with the AMDGPU RAS block for MMHUB. Power gating integrates with SMU DPM through `amdgpu_dpm_set_powergating_by_smu()`.

## Risks

Several paths skip register programming for SR-IOV VFs because the PF owns those registers; missing those checks can cause guest faults. Raven/Raven2/Renoir/Green Sardine aperture workarounds are hardware-specific and easy to regress. VMID configuration depends on `translate_further`, `num_level`, and `block_size` arithmetic. RAS decoding assumes EDC field tables align with the selected register definitions.

## Test/Build Signals

Build coverage depends on MMHUB 1.0 register symbols and SOC15 field macros. Runtime signals include successful GART enable/disable, absence of VM fault storms, correct clockgating flags from `get_clockgating()`, and MMHUB RAS log lines naming SEC/DED subblocks when counters are nonzero.
