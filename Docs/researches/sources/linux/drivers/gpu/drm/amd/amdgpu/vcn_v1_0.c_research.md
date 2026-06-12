# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/vcn_v1_0.c

## Purpose
This file implements AMDGPU VCN 1.0 support for a single VCN instance with one decode ring, two encode rings, and integrated JPEG v1.0 coordination. It handles firmware setup, SPG/DPG start-stop flows, clock and static power gating, ring packet emission, interrupt/fence dispatch, IP state dumping, and a secure-submission workaround for encrypted buffers.

## Important APIs/data structures
- `vcn_v1_0_ip_block` publishes VCN 1.0 as an AMDGPU VCN IP block.
- `vcn_v1_0_ip_funcs` provides the IP lifecycle plus idle, wait, clockgating, powergating, dump, and print callbacks.
- `vcn_v1_0_dec_ring_vm_funcs` and `vcn_v1_0_enc_ring_vm_funcs` define decode/encode ring behavior.
- `vcn_reg_list_1_0` enumerates registers used by IP state dump/print.
- Public helpers `vcn_v1_0_set_pg_for_begin_use` and `vcn_v1_0_ring_end_use` are declared in `vcn_v1_0.h` and coordinate VCN/JPEG power usage.

## Control flow
`vcn_v1_0_early_init` installs ring/IRQ callbacks, configures two encode rings, initializes JPEG, and loads VCN firmware metadata. `vcn_v1_0_sw_init` registers decode and encode interrupts, initializes firmware memory, overrides idle work, resumes firmware, initializes the decode and encode rings, records internal/external register addresses, enables optional firmware logging, initializes JPEG software state, and allocates IP dump storage. Hardware init ring-tests decode, both encode rings, and the JPEG decode ring.

Power and boot flow split on `AMD_PG_SUPPORT_VCN_DPG`: SPG mode directly disables static power gating and boots the VCPU, while DPG mode writes through DPG SRAM/register paths and separately manages JPEG and non-JPEG pause state. Stop paths wait for idle/clean LMI state, reset VCPU/LMI, and restore clock/static power gating. The idle worker counts VCN encode, VCN decode, and JPEG fences; when idle it gates power or disables DPM, otherwise it reschedules itself.

Ring command emission uses packet0 writes for decode commands and `VCN_ENC_CMD_*` packets for encode. Interrupt handling maps VCN 1.0 source IDs 124, 119, and 120 to decode, encode0, and encode1 fence processing.

## Dependencies
The implementation depends on `amdgpu_vcn`, `amdgpu_cs`, power-management helpers, SOC15 register access, VCN 1.0 register headers, MMHUB 9.1 VM registers, IRQ source IDs, and JPEG v1.0 entry points. Secure submission uses AMDGPU VM BO lookup and TTM validation to move encrypted GTT TMZ message buffers into VRAM on affected hardware.

## Integration points
The IP block integrates with AMDGPU IP discovery, the scheduler via `amdgpu_ring_init`, fence processing, JPEG v1.0 via shared idle/power sequencing, VM flush via `amdgpu_gmc_emit_flush_gpu_tlb`, firmware logging, and device dump/print paths. Ring begin/end hooks are custom because VCN 1.0 shares power constraints with JPEG and uses `vcn1_jpeg1_workaround`.

## Risks
DPG pause/unpause sequencing is fragile because it restores ring base and pointer registers after power transitions. VCN and JPEG share gating state, so missed mutex or delayed-work ordering can race with submissions. The secure-submission parser assumes message address writes appear as data0/data1 before a command write and only processes secure IBs. IP dump allocation failure is non-fatal, reducing debug visibility. Interrupt handling uses hard-coded source IDs rather than named constants in the switch.

## Test/build signals
Build coverage needs VCN 1.0, MMHUB 9.1, JPEG v1.0, TTM, and AMDGPU CS symbols. Runtime health is checked by decode/encode/JPEG `amdgpu_ring_test_helper` calls, ring IB tests, idle/powergating transitions, suspend/resume, secure TMZ submissions, and IP dump output for powered versus inactive instances.
