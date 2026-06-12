# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/uvd_v7_0.c

## Purpose
This file implements SOC15-era UVD 7.0 decode and UVD encode support. It supports one or two UVD hardware instances, harvested-instance detection, VM-mode decode and encode rings, PSP firmware loading registration, SR-IOV virtual-function MMSCH initialization, doorbell write pointers for virtualized encode rings, and SOC15 interrupt dispatch.

## Important APIs and Data Structures
- `uvd_v7_0_ip_block` exports UVD version 7.0.
- `uvd_v7_0_ip_funcs` provides lifecycle callbacks, with powergating left `NULL` and clockgating as a minimal unload hook.
- `uvd_v7_0_ring_vm_funcs` defines VM-mode decode ring behavior, including CS patching for the second UVD instance.
- `uvd_v7_0_enc_ring_vm_funcs` defines HEVC encode ring behavior with VM flushes, register waits/writes, fences, and doorbell-aware write pointers.
- `amdgpu_ih_clientid_uvds[]` maps UVD instance indexes to SOC15 IH client IDs.
- SR-IOV startup uses `struct mmsch_v1_0_init_header` and MMSCH command structures to build an MM scheduler initialization table.

## Control Flow
`early_init` checks Vega20 harvesting registers for up to two UVD instances and disables the block if all are harvested; otherwise it uses one instance. It selects one encode ring for SR-IOV VFs and two encode rings for bare metal, then installs ring and IRQ functions. `sw_init` registers system and encode interrupts for each non-harvested instance, calls common UVD setup, registers UVD firmware with PSP loading when applicable, initializes non-SR-IOV decode rings and all encode rings, configures encode-ring doorbells for SR-IOV, resumes UVD, and allocates the virtualization MM table.

`hw_init` starts either the direct hardware path or SR-IOV MMSCH path. Direct `uvd_v7_0_start` iterates non-harvested instances, disables DPG and dynamic clock gating, programs memory controller windows, resets/boots VCPU, enables interrupts, programs decode RBC state, and programs two encode ring buffers. SR-IOV `uvd_v7_0_sriov_start` writes an MMSCH table describing equivalent register operations, then `uvd_v7_0_mmsch_start` points VCE MMSCH mailbox registers at that table and polls for completion.

Decode ring commands use SOC15 instance-relative register addresses. For a second UVD instance, `uvd_v7_0_ring_patch_cs_in_place` rewrites packet register addresses from instance 0 offsets to instance 1 offsets. VM flushes call `amdgpu_gmc_emit_flush_gpu_tlb` and emit register waits against VM hub context page-table base registers. Encode rings use HEVC command opcodes and optionally doorbells for write-pointer updates. Interrupt processing maps `entry->client_id` to the UVD instance and `entry->src_id` to decode ring, encode ring 0, or encode ring 1.

## Dependencies
The implementation depends on AMDGPU core, common UVD code, command submission parsing, SOC15 helpers/register offsets, MMSCH v1.0 structures/macros, UVD 7.0 and VCE 4.0 register definitions, NBIF/MMHUB offsets, UVD 7 interrupt source IDs, PSP firmware loading metadata, virtualization MM tables, doorbells, ring/job/IB helpers, and DMA fences.

## Integration Points
SOC15 ASIC initialization references `uvd_v7_0_ip_block`. Common UVD code provides firmware memory and decode parser/test helpers. PSP firmware loading is integrated through `adev->firmware.ucode` entries. SR-IOV integration relies on `adev->virt.mm_table`, MMSCH mailbox registers in VCE space, and doorbell indices from `adev->doorbell_index.uvd_vce`. The AMDGPU IRQ subsystem routes per-instance SOC15 client IDs to the corresponding `adev->uvd.inst[j].irq`.

## Risks
- Multi-instance harvesting makes every loop over `adev->uvd.inst[]` conditional; missing harvest checks can touch disabled hardware.
- SR-IOV path intentionally avoids direct UVD register access in fini and uses MMSCH tables, so direct-path assumptions are unsafe for VFs.
- Doorbell and CPU write-pointer handling must stay coherent for virtualized encode rings.
- PSP and non-PSP firmware memory layouts differ in `uvd_v7_0_mc_resume`.
- CS patching assumes packet register/value pairs and instance offset layout; malformed or future packet formats could break address rewriting.
- `set_powergating_state` is not implemented and clockgating is effectively a no-op, leaving power policy to surrounding PM paths.

## Test and Build Signals
Success logs include `"UVD(%d) is enabled in VM mode"`, `"UVD(%d) ENC is enabled in VM mode"`, `"PSP loading UVD firmware"`, and `"UVD and UVD ENC initialized successfully."`. Failure signals include MMSCH mailbox timeout, unhandled client/source interrupts, encode ring test timeout, UVD non-response per instance, and ring allocation/test failures. Build signals require SOC15/MMSCH/UVD7/VCE4/MMHUB register headers and compatible AMDGPU ring callback APIs.
