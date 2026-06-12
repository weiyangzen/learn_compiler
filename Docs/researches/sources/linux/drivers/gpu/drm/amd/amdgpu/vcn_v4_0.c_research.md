# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/vcn_v4_0.c

## Purpose

This file implements the AMDGPU VCN 4.0 IP block. Compared with VCN 3.0, it uses a unified queue modeled as `ring_enc[0]`, initializes VCN 4 firmware shared state, supports RAS poison interrupt handling, handles SR-IOV MMSCH v4.0 initialization, and validates command submissions that may contain decode or AV1 encode sessions.

## Important APIs/data structures

- `vcn_v4_0_ip_block` exports the VCN 4.0 IP descriptor with major version 4, minor 0, revision 0.
- `vcn_v4_0_ip_funcs` provides AMDGPU IP lifecycle callbacks.
- `vcn_reg_list_4_0` lists registers used by VCN register dump support.
- `enum amdgpu_vcn_v4_0_sub_block`, declared in the paired header, defines the RAS sub-block space consumed by poison status queries.
- `struct amdgpu_vcn4_fw_shared` is the firmware shared-memory layout used by this generation. `vcn_v4_0_fw_shared_init()` sets unified queue flags, SQ enablement, SMU DPM interface type, the VCN 4.0.2 DRM key workaround, and optional firmware logging.
- `vcn_v4_0_unified_ring_vm_funcs` defines the unified ring's scheduler, IB, VM flush, test, reset, and register-wait/write hooks.
- `vcn_v4_0_ras_hw_ops` and `vcn_v4_0_ras` provide VCN RAS poison status integration for selected IP versions.

## Control flow

`vcn_v4_0_early_init()` handles SR-IOV harvest configuration, marks hypervisor-disabled VCN instances harvested, assigns one encode ring per instance as the unified ring, installs unified ring, IRQ, and RAS hooks, and calls `amdgpu_vcn_early_init()` per instance. `vcn_v4_0_sw_init()` initializes non-harvested instances, resumes firmware, sets scheduler scores, registers unified and poison IRQ IDs, configures doorbells, initializes the unified ring, seeds firmware shared memory, installs DPG pause callbacks, computes supported reset types, optionally allocates the SR-IOV MM table, initializes RAS, register dumps, and reset-mask sysfs.

`vcn_v4_0_hw_init()` either runs `vcn_v4_0_start_sriov()` and marks unified rings ready for virtual functions, or enables the doorbell range and ring-tests each instance on bare metal. Startup on bare metal is in `vcn_v4_0_start()`: it ungates power, disables clock gating, configures LMI/MPC/cache windows from firmware header size, boots the VCPU, enables interrupts, programs the unified ring base/size/pointers, enables RB1, and clears firmware queue reset/DPG hold-off flags. The DPG variant `vcn_v4_0_start_dpg_mode()` performs equivalent setup through DPG-mode writes and optional PSP SRAM update.

Shutdown sets `FW_QUEUE_DPG_HOLD_OFF`, waits for idle and clean LMI state, stalls UMC, resets VCPU/LMI, clears status, and applies clock/static power gating. DPG shutdown unpauses, waits for ring drain, and clears DPG mode. Suspend/resume are wrappers around hardware fini/init plus firmware suspend/resume.

Command submission validation uses `vcn_v4_0_ring_patch_cs_in_place()`. It scans IB parameters for `RADEON_VCN_ENGINE_INFO`; decode submissions provide a message buffer that is parsed by `vcn_v4_0_dec_msg()`, while encode submissions are checked for AV1 session init. Decode codecs outside H264/HEVC/VP9 and AV1 encode work on nonzero VCN instances are redirected to instance 0 via `vcn_v4_0_limit_sched()`, unless VCN0 is harvested.

Interrupt handling in `vcn_v4_0_process_interrupt()` chooses the instance from `entry->ring_id` when SR-IOV ring-buffer decoupling is active, otherwise from the IH client ID. Unified queue interrupts process fences for `ring_enc[0]`; poison interrupts are routed through `amdgpu_vcn_process_poison_irq`.

## Dependencies

This file depends on VCN 4.0 register offset/mask headers, VCN 4.0 IRQ source definitions, SOC15 register macros, `mmsch_v4_0.h` structures/macros, VCN v2.0 ring emit helpers, AMDGPU VCN core helpers, AMDGPU CS/BO validation helpers, PM/DPM hooks, RAS helpers, DRM scheduler/fence APIs, and SR-IOV virtualization helpers.

## Integration points

- Integrates with the AMDGPU IP lifecycle through `vcn_v4_0_ip_block`.
- Uses `amdgpu_ring_init()` to register one unified ring per active instance under `AMDGPU_RING_TYPE_VCN_ENC`.
- Integrates with firmware through `amdgpu_vcn_setup_ucode()`, PSP or direct firmware cache addressing, `amdgpu_vcn4_fw_shared`, and firmware logging.
- Integrates with virtualization through MMSCH v4.0 mailbox initialization, SR-IOV doorbell layout, optional RB decoupling metadata, and hypervisor-disabled instance detection.
- Integrates with RAS through poison interrupt registration, `vcn_v4_0_enable_ras()`, poison-status query ops, and RAS late init supplied by common VCN code.
- Integrates with reset through per-queue reset support, `vcn_v4_0_ring_reset()`, and sysfs reset mask setup.

## Risks

- `vcn_v4_0_unified_ring_vm_funcs.secure_submission_supported` is modified conditionally at runtime for IP version 4.0.2; because it is a static shared function table, version-specific mutation must occur before rings use it.
- Submission patching parses user-controlled IB and message-buffer layouts; bounds checks are critical for safety.
- Scheduling restrictions depend on VCN0 availability and codec identification. Incorrect parsing can send unsupported workloads to nonzero instances or reject valid workloads.
- SR-IOV initialization manually builds MMSCH tables and firmware shared RB setup; mistakes can produce guest-only failures.
- RAS support is only attached for IP version 4.0.0 in `vcn_v4_0_set_ras_funcs()`, while `sw_init()` calls common RAS init unconditionally; support checks must remain consistent.
- DPG and non-DPG paths program similar registers through different mechanisms; divergence can cause power-state-specific regressions.

## Test/build signals

- Compile coverage must include VCN 4.0 register headers, MMSCH v4.0 structures, VCN v2.0 ring helpers, and RAS declarations.
- Runtime bring-up should show successful unified ring tests on all non-harvested instances.
- SR-IOV validation should include MMSCH mailbox response success and ready unified rings.
- Fence completion after `VCN_4_0__SRCID__UVD_ENC_GENERAL_PURPOSE` interrupts validates the unified IRQ path.
- RAS validation should cover poison IRQ registration and `query_poison_status` reading `regUVD_RAS_VCPU_VCODEC_STATUS`.
- Reset testing should exercise `vcn_v4_0_ring_reset()` and confirm the unified ring works after stop/start.
