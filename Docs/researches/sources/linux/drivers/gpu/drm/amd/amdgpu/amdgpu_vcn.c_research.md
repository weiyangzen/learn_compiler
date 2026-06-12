# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_vcn.c

## Purpose
`amdgpu_vcn.c` implements the modern VCN media block for decode, encode, unified queue operation, firmware shared memory, power gating, firmware logging, RAS handling, per-instance reset, sysfs/debugfs controls, and ring tests.

## Important APIs/Data Structures
- `amdgpu_vcn_early_init/sw_init/sw_fini` load per-instance or shared firmware, allocate VCPU and optional DPG SRAM BOs, initialize locks/work, and set firmware shared memory.
- `amdgpu_vcn_suspend/resume` save or restore VCPU BO state, with special handling for RAS/DPC resets.
- `amdgpu_vcn_ring_begin_use/end_use` manage submission counters, power-gating locks, DPG pause state, and video workload profile.
- Decode/encode test paths include `amdgpu_vcn_dec_ring_test_ring`, `amdgpu_vcn_dec_sw_ring_test_ring`, `amdgpu_vcn_dec_ring_test_ib`, `amdgpu_vcn_dec_sw_ring_test_ib`, `amdgpu_vcn_enc_ring_test_ring`, `amdgpu_vcn_enc_ring_test_ib`, and `amdgpu_vcn_unified_ring_test_ib`.
- Firmware logging APIs expose a debugfs log buffer and initialize firmware shared logging fields.
- RAS APIs register VCN RAS, process poison IRQs, and route SR-IOV VF poison events through virtualization ops.
- Reset/dump APIs include `amdgpu_vcn_ring_reset`, `amdgpu_vcn_reg_dump_init`, `amdgpu_vcn_dump_ip_state`, and `amdgpu_vcn_print_ip_state`.

## Control Flow
Early init decodes the firmware prefix and loads either per-instance firmware or instance 0 firmware shared across instances. Software init initializes instance locks and counters, applies the Steam Deck indirect-SRAM quirk, decides unified queue mode for VCN4+, calculates BO size for firmware shared structures and optional logs, and allocates VCPU/DPG memory. Runtime submissions ungate power and schedule delayed idle work; idle work gates the instance once fences and submission counters drop to zero. Ring tests build small direct IBs, optionally add unified-queue headers/checksums, submit them, and wait on fences.

## Dependencies
This file depends on Linux firmware, DMI, PCI, debugfs, DRM device helpers, AMDGPU PM/DPM, reset, BO/IB/job/fence/ring infrastructure, PSP firmware loading, RAS APIs, sysfs device files, and VCN register definitions from SOC headers.

## Integration Points
VCN state lives in `adev->vcn` and each `adev->vcn.inst[i]`. The file integrates with ASIC IP blocks through callbacks stored in `amdgpu_vcn_inst` (`set_pg_state`, `pause_dpg_mode`, `reset`), with PSP for firmware/DPG SRAM loading, with debugfs/sysfs for diagnostics and control, with DRM scheduler readiness for unified queue scheduling, and with SR-IOV virtualization through RAS poison forwarding.

## Risks
VCN is heavily version-dependent: firmware shared structure layout, unified queues, disabled encode/decode blocks, firmware loading rules, and ring test composition vary by IP version. Power-gating and DPG pause state rely on counters staying balanced across begin/end use. Debugfs firmware log reads trust firmware-maintained pointers and must reject out-of-range values. Engine reset stops scheduler queues and must restart them only after successful reset/testing. Per-instance firmware release must avoid double release when firmware is shared.

## Test/Build Signals
Build signals include VCN firmware names, debugfs/sysfs guards, RAS registration, PSP update APIs, and ring test signatures. Runtime signals include firmware version logs per instance, successful decode/encode/unified IB tests, visible `vcn_reset_mask`, optional `amdgpu_vcn_*_fwlog` debugfs nodes, `amdgpu_vcn_sched_mask` on multi-instance unified queues, power profile transitions, RAS poison dispatch, and IP dump output after reset/debug capture.
