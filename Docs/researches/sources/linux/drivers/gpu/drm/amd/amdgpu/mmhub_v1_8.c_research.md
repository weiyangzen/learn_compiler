# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v1_8.c

## Purpose

This file implements MMHUB 1.8 support. It extends the MMHUB 1.x pattern to multi-instance AID programming, optional SR-IOV indirect L1 TLB programming through PSP, updated RAS error-status register handling, and ACA binding for MMHUB errors.

## Important APIs/Data Structures

- `mmhub_v1_8_funcs` exports the MMHUB function table.
- `mmhub_v1_8_ras` exports RAS hardware ops plus a custom `ras_late_init` that binds ACA info.
- `mmhub_v1_8_setup_vm_pt_regs()` and most init helpers iterate `adev->aid_mask` with `for_each_inst()`.
- `mmhub_v1_8_ce_reg_list[]`, `mmhub_v1_8_ue_reg_list[]`, and `mmhub_v1_8_ras_memory_list[]` drive generic RAS error count helpers.
- `mmhub_v1_8_aca_info` describes SMU ACA bank parsing and validity checks for MMHUB-related ACA errors.

## Control Flow

GART enable initializes page table base/ranges, system aperture and fault defaults, TLB, snoop overrides, L2 cache, system domain, identity aperture, VMID contexts, and invalidation ranges across enabled AID/MMHUB instances. If SR-IOV requires indirect L1 TLB programming, the TLB value is sent through `psp_reg_program_no_ring()` instead of direct register writes.

RAS query first verifies MMHUB RAS support, then iterates all AID instances and calls generic register-list helpers for CE and UE counts. Counts are attributed to socket/die information from SMUIO. RAS reset similarly iterates instances and clears CE/UE status lists. ACA late init binds MMHUB ACA bank operations after normal RAS block late init.

## Dependencies

The implementation depends on AMDGPU core state, MMHUB 1.8 generated register headers, SOC15 helpers, RAS helpers, PSP no-ring register programming, SMUIO socket/die reporting, ACA helper APIs, `adev->aid_mask`, SR-IOV capability helpers, and GMC/VM manager state including `pdb0_bo` and XGMI migration mode.

## Integration Points

The function table integrates with GMC/MMHUB setup and VMID page table updates. RAS integration uses both traditional RAS register lists and ACA bank processing. PSP integration is used for restricted SR-IOV register programming. Multi-instance programming ties MMHUB setup to `adev->aid_mask` rather than a single MMHUB instance.

## Risks

Instance iteration is central; an incorrect `aid_mask` can leave an MMHUB instance unprogrammed or cause invalid register access. SR-IOV indirect TLB programming depends on PSP availability and the specific `PSP_REG_MMHUB_L1_TLB_CNTL` contract. `mmhub_v1_8_get_clockgating()` is empty, so callers cannot infer MMHUB clockgating state from this implementation. ACA filtering assumes SMU bank instance/error-code encodings match the listed MMHUB codes.

## Test/Build Signals

Build success confirms register lists, ACA types, and PSP interfaces are available. Runtime signals include successful GART enable on all AID instances, no SR-IOV L1 TLB programming failures, RAS CE/UE statistics per die, and successful `amdgpu_ras_bind_aca()` during RAS late init.
