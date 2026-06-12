# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/vcn_v2_0.c

## Purpose
This file implements AMDGPU VCN 2.0 support for a single VCN instance. It modernizes VCN 1.x behavior with doorbell-backed rings, firmware shared-memory multi-queue flags, SR-IOV MMSCH v2.0 setup, reset-mask/sysfs support, and exported decode/encode ring packet helpers reused by later generations.

## Important APIs/data structures
- `vcn_v2_0_ip_block` and `vcn_v2_0_ip_funcs` publish the IP lifecycle and debug callbacks.
- `vcn_v2_0_dec_ring_vm_funcs` and `vcn_v2_0_enc_ring_vm_funcs` define ring operations and reset hooks.
- Exported ring emitters declared in `vcn_v2_0.h` include decode start/end/nop/fence/IB/reg-wait/VM-flush/wreg and encode end/fence/IB/reg-wait/VM-flush/wreg.
- `vcn_reg_list_2_0` supplies the common VCN dump register list.
- Internal register offset constants abstract firmware-visible packet registers from SOC15 external offsets.

## Control flow
`vcn_v2_0_early_init` selects one encode ring for SR-IOV VFs or two otherwise, installs callbacks, and runs common VCN early init. `vcn_v2_0_sw_init` registers decode/encode interrupts, initializes firmware memory, sets doorbell indices for decode and encode rings, initializes internal/external command register mappings, sets pause/reset callbacks, allocates the MM table, sets `AMDGPU_VCN_MULTI_QUEUE_FLAG`, enables optional firmware logging, initializes register dump, and creates reset-mask sysfs state.

Hardware init opens the NBIO VCN doorbell range, optionally runs the SR-IOV MMSCH start path, tests the decode ring, disables decode scheduling for SR-IOV, then tests encode rings. Direct start either enters DPG mode or powers the block, programs memory windows including `fw_shared`, boots the VCPU, initializes decode/encode ring bases under firmware queue reset flags, and enables interrupts. DPG start can write direct registers or indirect SRAM through PSP update. Stop paths drain rings, reset VCPU/LMI, disable DPM, and gate power. Interrupt processing maps VCN 2.0 source IDs to decode, general-purpose encode, and low-latency encode fences.

## Dependencies
The file depends on `amdgpu_vcn`, PM/DPM helpers, PSP SRAM update support, SOC15 register macros, VCN 2.0 register headers, IRQ source IDs, MMSCH v2.0 structures/macros, DRM device lifetime helpers, NBIO doorbell range programming, and AMDGPU reset-mask/sysfs utilities.

## Integration points
VCN 2.0 integrates with AMDGPU IP registration through `vcn_v2_0_ip_block`, scheduler ring setup through `amdgpu_ring_init`, VM management through `amdgpu_gmc_emit_flush_gpu_tlb`, reset through `amdgpu_vcn_ring_reset` and per-queue reset capability, virtualization through `adev->virt.mm_table`, and debug through common VCN dump/print helpers.

## Risks
SR-IOV start only programs instance 0 and disables the decode scheduler after testing, so assumptions about available queues differ by virtualization mode. Doorbell pointer reads/writes require valid `wptr_cpu_addr` setup. DPG indirect SRAM boot depends on PSP update success and correct SRAM cursor initialization. Queue reset flags in firmware shared memory must bracket ring pointer/base programming correctly. The code skips many register operations in SR-IOV, which can hide regressions in VF-only paths.

## Test/build signals
Build coverage requires MMSCH v2.0, PSP, reset-mask, and VCN 2.0 register definitions. Runtime health is indicated by `vcn_v2_0_dec_ring_test_ring`, `amdgpu_ring_test_helper` on encode rings, sysfs reset-mask initialization, suspend/resume, DPG and non-DPG power transitions, SR-IOV MMSCH mailbox completion, and interrupt-driven fence completion for all ring types.
