# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/vcn_v3_0.c

## Purpose

This file implements the AMDGPU VCN 3.0 IP block glue for firmware setup, software and hardware lifecycle, ring setup, power management, SR-IOV MMSCH initialization, interrupt dispatch, reset, and command submission validation. VCN 3.0 exposes a dedicated decode ring plus up to two encode rings per VCN instance, with special handling for harvested instances and for SR-IOV virtual functions.

## Important APIs/data structures

- `vcn_v3_0_ip_block` exports the VCN 3.0 `amdgpu_ip_block_version`, pointing at `vcn_v3_0_ip_funcs`.
- `vcn_v3_0_ip_funcs` wires the IP lifecycle callbacks: `early_init`, `sw_init`, `hw_init`, suspend/resume, idle checks, clockgating, powergating, and VCN state dump helpers.
- `vcn_reg_list_3_0` lists VCN registers included in the VCN register dump path.
- `amdgpu_ih_clientid_vcns[]` maps logical VCN instances to interrupt client IDs `SOC15_IH_CLIENTID_VCN` and `SOC15_IH_CLIENTID_VCN1`.
- `vcn_v3_0_dec_ring_vm_funcs`, `vcn_v3_0_dec_sw_ring_vm_funcs`, and `vcn_v3_0_enc_ring_vm_funcs` define ring operations for decode, optional decode software ring mode, and encode rings.
- `adev->vcn.inst[i]` is the central per-instance state: rings, firmware shared memory, internal/external register offsets, scheduler score, power gating callbacks, reset callback, and DPG pause state.
- `struct amdgpu_fw_shared` carries VCN 3.0 firmware-visible flags such as software ring enablement, multi-queue enablement, RB state, queue reset bits, and SMU interface information.

## Control flow

Initialization starts in `vcn_v3_0_early_init()`, which configures instance count and encode ring count, rejects a fully harvested block, installs ring and IRQ function tables, assigns `set_pg_state`, and calls `amdgpu_vcn_early_init()` for each instance. `vcn_v3_0_sw_init()` then initializes each non-harvested instance, resumes firmware memory, programs internal register offsets, registers decode and encode IRQ source IDs, initializes decode and encode rings with doorbells, sets firmware shared flags, enables optional firmware logging, installs DPG pause/reset callbacks, initializes supported reset masks, and sets up SR-IOV MM tables, register dumps, and reset-mask sysfs.

Hardware startup is driven by `vcn_v3_0_hw_init()`. In SR-IOV it delegates register programming to `vcn_v3_0_start_sriov()` and marks rings ready unless the hypervisor disabled them. In bare-metal operation it enables doorbell ranges and runs ring tests. `vcn_v3_0_start()` is the main non-SR-IOV bring-up path: enable DPM for VCN, optionally enter DPG startup, ungate power, disable clock gating, program LMI/MPC/cache windows, boot the VCPU, configure decode and encode ring buffer registers, and clear queue reset flags. `vcn_v3_0_stop()` performs the inverse by waiting for idle and clean LMI state, stalling UMC, resetting VCPU/LMI, clearing status, enabling clock and static power gating, and disabling DPM.

DPG mode has a separate path: `vcn_v3_0_start_dpg_mode()` writes DPG-mode registers directly or into PSP SRAM, initializes the decode ring, and synchronizes firmware shared RB pointers; `vcn_v3_0_stop_dpg_mode()` waits for ring drain and exits DPG mode; `vcn_v3_0_pause_dpg_mode()` pauses or unpauses DPG and restores encode/decode pointers on pause for non-3.0.33 hardware.

Submission patching happens through `vcn_v3_0_ring_patch_cs_in_place()`. For decode work submitted to a nonzero instance, it locates the firmware message buffer programmed through internal GPCOM registers and calls `vcn_v3_0_dec_msg()`. That parser validates BO bounds and message layout, then forces non-H264/HEVC/VP9 decode traffic to instance 0 through `vcn_v3_0_limit_sched()`.

Interrupts enter `vcn_v3_0_process_interrupt()`, which derives the VCN instance from the IH client ID and dispatches fence processing to decode, encode general-purpose, or encode low-latency rings according to the VCN 2.0 source ID values used by this generation.

## Dependencies

This implementation depends on the AMDGPU VCN core helpers (`amdgpu_vcn_*`), ring and scheduler helpers, CS parsing and BO mapping helpers, SOC15 register access macros, VCN 3.0 register offset/mask headers, VCN 2.0 ring command helpers, MMSCH 3.0 command structures for SR-IOV, PM/DPM hooks, DRM device enter/exit handling, and interrupt registration through `amdgpu_irq_add_id()`.

## Integration points

- The file integrates into the AMDGPU IP discovery/lifecycle system through `vcn_v3_0_ip_block`.
- It integrates with command submission through ring function tables and `patch_cs_in_place`.
- It integrates with firmware through `amdgpu_vcn_setup_ucode()`, `amdgpu_vcn_resume()`, PSP firmware load addressing, firmware shared memory, and optional VCN firmware logging.
- It integrates with virtualization through SR-IOV doorbell layout, `amdgpu_virt_alloc_mm_table()`, `vcn_v3_0_start_sriov()`, and hypervisor-disabled ring checks.
- It integrates with reset handling by setting `adev->vcn.supported_reset`, installing `vcn_v3_0_reset`, and exposing sysfs reset masks.
- It integrates with power management through DPM enable/disable, `set_pg_state`, static power gating, DPG pause, and clockgating callbacks.

## Risks

- Ring doorbell index formulas differ between SR-IOV and bare metal; incorrect arithmetic can route writes to the wrong ring.
- The decode message parser directly maps and validates user-submitted BO content; missing bounds checks would create a security-sensitive parser bug.
- Instance scheduling constraints assume only instance 0 can handle AV1-like non-H264/HEVC/VP9 decode traffic; harvest state must be correct or valid workloads can fail with `-EINVAL`.
- DPG pause/resume manipulates firmware shared queue reset state and hardware pointers; ordering bugs could desynchronize firmware and driver ring state.
- The SR-IOV MMSCH table path builds register-write packets manually and waits on mailbox responses; size or header mistakes can leave VCN unavailable in guests.
- IP version `3.0.33` disables encode rings and bypasses encode setup; code paths must consistently respect `num_enc_rings`.

## Test/build signals

- Build coverage should compile this file with the VCN 3.0 offset/mask headers, MMSCH v3.0 structures, and VCN v2.0 ring helpers.
- Runtime smoke signals include successful `amdgpu_ring_test_helper()` for decode and all encode rings on bare metal, and ready rings after `vcn_v3_0_start_sriov()` for virtual functions.
- Interrupt correctness is visible through fence completion on decode and encode rings after VCN trap interrupts.
- Reset support is exposed through `amdgpu_vcn_sysfs_reset_mask_init()` and `adev->vcn.supported_reset`.
- Power-management regressions should show up as failures in suspend/resume, DPG pause/unpause, VCN idle waits, or ring tests after ungating.
