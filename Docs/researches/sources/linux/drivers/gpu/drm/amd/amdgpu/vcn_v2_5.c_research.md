# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/vcn_v2_5.c

## Purpose
This file implements AMDGPU VCN 2.5 and VCN 2.6 support. Compared with VCN 2.0, it handles multiple VCN instances, harvested-instance detection, per-instance doorbells and interrupts, shared VCN 2.0 packet helpers, SR-IOV MMSCH v1.1 table generation, VCN 2.6 RAS poison handling, and multi-instance power/idle accounting.

## Important APIs/data structures
- `vcn_v2_5_ip_block` and `vcn_v2_6_ip_block` publish two IP versions sharing the same lifecycle implementation.
- `vcn_v2_5_ip_funcs` and `vcn_v2_6_ip_funcs` provide lifecycle, idle, wait, clockgating, powergating, dump, and print callbacks.
- `vcn_v2_5_dec_ring_vm_funcs` and `vcn_v2_5_enc_ring_vm_funcs` use local pointer callbacks but reuse VCN 2.0 packet emitters for most command emission.
- `vcn_reg_list_2_5` drives common VCN register dump support.
- `vcn_v2_6_ras_hw_ops` and `vcn_v2_6_ras` connect VCN 2.6 poison-status querying to the AMDGPU RAS framework.

## Control flow
Early init sets two VCN instances for SR-IOV or reads `mmCC_UVD_HARVESTING` to skip disabled instances. It installs ring, IRQ, and RAS callbacks, assigns `set_pg_state`, and runs common VCN early init per active instance. Software init loops active instances, registers decode/encode/poison interrupts, initializes firmware state, overrides idle work, resumes firmware, records internal/external packet register offsets, initializes doorbell-backed decode and encode rings, sets multi-queue firmware flags, installs reset callbacks, initializes RAS software state, allocates the virtualization MM table, initializes register dump, and creates reset-mask sysfs state.

Hardware init loops active instances. In SR-IOV it uses `vcn_v2_5_sriov_start` and adjusts scheduler readiness; otherwise it programs per-instance NBIO doorbell ranges and tests decode plus encode rings. Start/stop paths mirror VCN 2.0 but index through `vinst->inst`, skip harvested instances, and update per-instance firmware shared-memory queue reset flags. DPG mode can use indirect SRAM and enables VCN 2.6 RAS registers when the IP version is 2.6. The idle worker aggregates fences across all active instances and gates VCN only when no fences or total submissions remain.

Interrupt processing maps `entry->client_id` to VCN instance 0 or 1, then maps source IDs to decode, general-purpose encode, or low-latency encode fences. RAS poison interrupts are delegated to `amdgpu_vcn_process_poison_irq`; poison querying reads `mmUVD_RAS_VCPU_VCODEC_STATUS`.

## Dependencies
The file depends on VCN 2.5 register headers, VCN 2.0 helper declarations, MMSCH v1.0/v1.1 structures, SOC15 access macros, PM/DPM and profile helpers, AMDGPU VCN common firmware/dump/reset/RAS helpers, NBIO doorbell programming, IRQ client IDs for VCN0/VCN1, and IP version checks.

## Integration points
It integrates with AMDGPU IP registration through both IP block descriptors, scheduler rings through per-instance `ring_dec` and `ring_enc[]`, virtualization through `adev->virt.mm_table`, RAS through `adev->vcn.ras`, debug through common VCN dump/print functions, and power management through `amdgpu_device_ip_set_powergating_state`, `amdgpu_vcn_get_profile`, and `amdgpu_vcn_put_profile`.

## Risks
Multi-instance loops must consistently honor `harvest_config`; missed checks can touch disabled hardware. Ring `me` stores the VCN instance, so reused VCN 2.0 packet helpers depend on correct `me` assignment. SR-IOV uses different ring readiness and MMSCH programming than bare metal. RAS poison support is conditional on IP version 2.6 but poison IRQs are registered in the shared init loop. Shared idle work is anchored on instance 0 while counting all instances, so submission counters and delayed work ordering are important.

## Test/build signals
Build coverage requires VCN 2.5 registers, VCN 2.0 helper symbols, MMSCH v1.1 structures, and RAS helpers. Runtime signals include per-instance ring tests, harvested-instance boot with one and two disabled instances, SR-IOV MMSCH mailbox completion, DPG and non-DPG suspend/resume, reset-mask sysfs setup, RAS poison interrupt/query paths on VCN 2.6, and fence completion for both interrupt client IDs.
