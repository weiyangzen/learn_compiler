# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/vcn_v5_0_1.c

## Purpose
This file implements VCN 5.0.1 support, extending the VCN 5 lifecycle with AID-aware instance mapping, SR-IOV MMSCH startup, RAS/ACA poison handling, RRMT capability detection, and coordinated VCN/JPEG reset behavior. It exports `vcn_v5_0_1_ip_block`.

## Important APIs/Data Structures
Core exported data is `const struct amdgpu_ip_block_version vcn_v5_0_1_ip_block`. Internal tables and callbacks include `vcn_reg_list_5_0_1[]`, `vcn_v5_0_1_ip_funcs`, `vcn_v5_0_1_unified_ring_vm_funcs`, `vcn_v5_0_1_irq_funcs`, `vcn_v5_0_1_ras_irq_funcs`, `vcn_v5_0_1_ras`, and `vcn_v5_0_1_aca_info`. The file uses `struct amdgpu_vcn5_fw_shared`, `struct amdgpu_fw_shared_rb_setup`, MMSCH v5 command/header structures, `struct aca_bank`, `struct aca_handle`, and JPEG ring state during reset.

Ring functions use VCN 4.0.3 packet helpers for VM flush, HDP flush, WREG, and REG_WAIT. RAS functions query `regUVD_RAS_VCPU_VCODEC_STATUS`, bind ACA bank parsing, and use error code filters for VCN `[D|V|S]` errors. Late init decides per-queue reset support based on MP0 firmware version, DPM reset support, and non-SR-IOV mode.

## Control Flow
`early_init` configures one unified encode ring per instance, installs ring/IRQ/RAS callbacks, assigns `set_pg_state`, and calls common VCN early init. `late_init` computes supported reset masks and conditionally enables per-queue reset. `sw_init` registers unified and poison IRQs on a shared IRQ source, initializes each VCN instance, sets AID-aware doorbells and MMHUB selection, initializes rings, initializes firmware shared memory, allocates SR-IOV MM tables, initializes RAS if supported, registers dumps, and creates reset sysfs.

`hw_init` has a distinct SR-IOV path: it builds and submits an MMSCH init table, resets write pointers, writes doorbells, and marks rings ready. Bare-metal mode checks RRMT, initializes doorbell ranges, refreshes firmware shared memory, and ring-tests each instance. Start/stop paths are AID/GET_INST aware and support both DPG and direct VCPU boot. Ring reset locks the VCN reset mutex, pauses JPEG scheduling, powers JPEG if needed, calls `amdgpu_dpm_reset_vcn`, restarts VCN DPG mode, completes the reset helper, restores JPEG power state, and retests JPEG rings.

## Dependencies
The file depends on AMDGPU VCN/PM core helpers, SOC15/SOC24 register access, generated VCN 5 offsets/masks, VCN 5 IRQ source IDs, `vcn_v5_0_0.h`, `vcn_v5_0_1.h`, VCN 4.0.3 ring packet helpers, MMSCH v5 command definitions, DRM scheduler/fence helpers, DPM reset support, SR-IOV MM tables, RAS core, and ACA parsing/cache APIs.

## Integration Points
The AMDGPU IP framework consumes `vcn_v5_0_1_ip_funcs`. The ring scheduler uses `adev->vcn.inst[i].ring_enc[0]`, AID-derived names, and `AMDGPU_RING_PRIO_DEFAULT`. IRQ integration uses a shared `adev->vcn.inst->irq` plus a separate `ras_poison_irq`. RAS integration assigns `adev->vcn.ras`, initializes the VCN RAS block, binds ACA information, and requests the poison IRQ in RAS late init. Reset integration crosses into JPEG through `adev->jpeg.jpeg_pg_lock`, JPEG ring schedulers, and JPEG ring tests.

## Risks
Several code patterns deserve attention: `amdgpu_vcn_suspend(adev, i)` is duplicated in `sw_fini`; `regUVD_RB_RPTR` is written twice during DPG start; shared `adev->vcn.inst->irq` and `ras_poison_irq` mean instance accounting depends on `node_id_to_phys_map` and AID mapping being correct. The SR-IOV MMSCH path indexes both logical and physical instances and uses firmware shared RB setup, so off-by-instance bugs are plausible. Reset paths are lock-order sensitive because VCN reset also affects JPEG. ACA filtering is tied to hard-coded error codes and `mmSMNAID_AID0_MCA_SMU`.

## Test/Build Signals
Build should cover MMSCH v5 structures, ACA/RAS symbols, JPEG reset helpers, generated VCN 5 registers, and `regVCN_RRMT_CNTL` from the header. Runtime signals include successful MMSCH mailbox response for SR-IOV, ring test and IB test success, RRMT capability detection, RAS late init/ACA binding, poison IRQ processing, DPM VCN reset success, JPEG post-reset ring tests, and clean suspend/resume without VCPU boot timeout messages.
