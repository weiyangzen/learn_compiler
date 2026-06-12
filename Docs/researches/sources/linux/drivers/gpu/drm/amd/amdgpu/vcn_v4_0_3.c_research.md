# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/vcn_v4_0_3.c

## Purpose

This file implements AMDGPU VCN 4.0.3 support. It is a VCN 4 unified-ring implementation specialized for newer multi-AID/topology handling, RRMT-aware register offsets, exported VCN ring emit helpers, per-queue reset through DPM/PSP gating checks, JPEG coordination during VCN reset, and richer RAS/ACA integration.

## Important APIs/data structures

- `vcn_v4_0_3_ip_block` exports the VCN 4.0.3 IP descriptor with a `late_init` callback.
- `vcn_reg_list_4_0_3` lists registers used by VCN register dump support.
- `NORMALIZE_VCN_REG_OFFSET()` and `vcn_v4_0_3_normalizn_reqd()` control whether ring-emitted register offsets are normalized when RRMT is not enabled.
- `vcn_v4_0_3_unified_ring_vm_funcs` defines the unified ring and uses VCN 4.0.3-specific VM flush, HDP flush, register wait/write, and reset hooks.
- Exported helper functions declared in the header are `vcn_v4_0_3_enc_ring_emit_reg_wait()`, `vcn_v4_0_3_enc_ring_emit_wreg()`, `vcn_v4_0_3_enc_ring_emit_vm_flush()`, and `vcn_v4_0_3_ring_emit_hdp_flush()`.
- `struct amdgpu_vcn4_fw_shared` is initialized with unified queue flags and SQ enablement by `vcn_v4_0_3_fw_shared_init()`.
- `vcn_v4_0_3_ras_hw_ops`, `vcn_v4_0_3_ras`, `vcn_v4_0_3_ue_reg_list`, and `vcn_v4_0_3_aca_info` wire poison checks, UE count/reset, and ACA bank parsing into AMDGPU RAS.

## Control flow

`vcn_v4_0_3_early_init()` assigns one unified ring per VCN instance, installs ring/IRQ/RAS function pointers, assigns `set_pg_state`, and calls `amdgpu_vcn_early_init()`. `vcn_v4_0_3_late_init()` computes soft full reset support and conditionally enables per-queue reset only when DPM VCN reset is supported, PSP SOS firmware is new enough for the relevant program, and the device is not an SR-IOV VF.

`vcn_v4_0_3_sw_init()` registers one shared unified IRQ source and one poison IRQ source, initializes every VCN instance, assigns doorbells based on physical VCN instance and SR-IOV mode, routes rings to `AMDGPU_MMHUB0(aid_id)`, initializes rings, firmware shared memory, optional DPG pause callbacks, SR-IOV MM tables, optional RAS, register dumps, and reset-mask sysfs.

Bare-metal hardware init detects RRMT enablement, initializes doorbell ranges per AID through `vcn_v4_0_3_hw_init_inst()`, reinitializes firmware shared memory after fatal RAS cases, and ring-tests each instance. SR-IOV hardware init delegates to `vcn_v4_0_3_start_sriov()` and marks unified rings ready. `vcn_v4_0_3_start()` and `vcn_v4_0_3_start_dpg_mode()` configure LMI/MPC/cache windows, boot the VCPU, program GFX8/GFX10 address config where applicable, initialize the unified ring, enable RAS, and clear firmware queue reset/hold-off flags. `GET_INST(VCN, i)` is used heavily to translate logical instance IDs to physical register instances.

Shutdown and power gating are handled by `vcn_v4_0_3_stop()`, `vcn_v4_0_3_stop_dpg_mode()`, `vcn_v4_0_3_pause_dpg_mode()`, and `vcn_v4_0_3_set_pg_state()`. SR-IOV guests do not control VCN power gating and force the current state to ungated.

Ring reset is distinct from earlier VCN 4.0 code. `vcn_v4_0_3_ring_reset()` takes the VCN instance reset mutex and JPEG power-gating lock because resetting VCN also resets JPEG. It ungates JPEG if necessary, stops JPEG schedulers, begins the VCN ring reset helper, calls `amdgpu_dpm_reset_vcn()`, re-detects RRMT, reinitializes VCN hardware and DPG state, completes the ring reset helper, restores JPEG power state, retests JPEG rings, and restarts JPEG schedulers.

Interrupt handling uses `node_id_to_phys_map[entry->node_id]` and each instance's `aid_id` to identify the VCN instance, then processes fences for the unified ring. Unknown node mappings warn once. Poison interrupts use common VCN poison processing.

RAS flow includes query/reset of uncorrectable error counters for VIDD/VIDV registers, poison status checks for `AMDGPU_VCN_V4_0_3_VCPU_VCODEC`, ACA bank parsing for UE/CE records, ACA bank validity filtering by SMU instance and VCN error codes, RAS late init that gets the poison IRQ and binds ACA, and RAS enablement that programs VCN RAS control plus VCPU and system interrupt enables.

## Dependencies

This file depends on VCN 4.0.3 register offset/mask headers, VCN 4.0 IRQ source definitions, SOC15 register macros, `mmsch_v4_0_3.h`, VCN v2.0 ring emit helpers, AMDGPU VCN core, AMDGPU ring/reset helpers, DPM reset support, PSP SOS firmware version data, JPEG ring and power-gating state, RAS and ACA helpers, SR-IOV MM-table helpers, firmware shared-memory structures, and node/AID mapping data.

## Integration points

- Integrates with the AMDGPU IP lifecycle through `vcn_v4_0_3_ip_block`, including `late_init`.
- Integrates with unified VCN scheduling through one `AMDGPU_RING_TYPE_VCN_ENC` ring per instance.
- Exposes VCN 4.0.3 ring emit helpers for other compilation units through the paired header.
- Integrates with MMHUB topology by assigning ring `vm_hub` from `aid_id`.
- Integrates with SR-IOV through MMSCH v4.0.3 init headers, per-physical-instance mailbox programming, and different doorbell spacing.
- Integrates with per-queue reset through DPM reset, PSP firmware version gating, and JPEG reset coordination.
- Integrates with RAS through poison IRQs, error-count operations, ACA binding, and RAS enable registers.

## Risks

- The file mixes logical VCN indices, physical `GET_INST(VCN, i)` indices, and AID IDs; using the wrong index can program the wrong register instance, ring, firmware memory, or interrupt target.
- `vcn_v4_0_3_fw_shared_init()` is called with `vcn_inst` in the SR-IOV path while most other paths use logical instance indices; this relies on topology assumptions that should be reviewed for nontrivial mappings.
- Interrupt instance selection depends on `node_id_to_phys_map` and `aid_id`; bad topology data can drop or misroute fence processing.
- Ring reset affects JPEG, so lock ordering and power-state restoration are critical to avoid deadlocks or leaving JPEG schedulers stopped.
- The HDP flush hook is intentionally empty because VCN access does not work when RRMT is enabled; callers must tolerate no VCN-ring HDP flush.
- Register offset normalization changes command packets depending on RRMT capability; incorrect RRMT detection can break VM flush or register wait/write packets.
- RAS late init both requests IRQs and binds ACA; failures must unwind correctly through `amdgpu_ras_block_late_fini()`.

## Test/build signals

- Build coverage should verify the exported helper prototypes match the definitions and that VCN 4.0.3 register, MMSCH, RAS, ACA, and JPEG symbols are available.
- Runtime bring-up should pass unified ring tests on each VCN instance and use the expected MMHUB/AID routing.
- SR-IOV validation should cover MMSCH mailbox success per physical VCN instance and correct doorbell spacing.
- Reset validation should exercise `vcn_v4_0_3_ring_reset()` with JPEG gated and ungated, confirming VCN and JPEG rings work afterward.
- RRMT validation should cover both normalized and non-normalized register emission paths.
- RAS validation should cover UE count query/reset, poison interrupt processing, ACA binding, and RAS enable register programming.
