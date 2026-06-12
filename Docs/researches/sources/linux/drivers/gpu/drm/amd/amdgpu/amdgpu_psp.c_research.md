# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_psp.c

## Purpose

`amdgpu_psp.c` is the main Platform Security Processor integration layer. It selects ASIC-specific PSP operations, loads PSP and non-PSP firmware, creates the PSP command ring and trusted memory region, manages trusted applications, supports suspend/resume/reset, exposes firmware update/debug interfaces, and registers the PSP AMDGPU IP block versions.

## Important APIs/data structures

- IP lifecycle: `psp_early_init`, `psp_sw_init`, `psp_sw_fini`, `psp_hw_init`, `psp_hw_fini`, `psp_suspend`, `psp_resume`, and `psp_ip_funcs`.
- Command transport: `psp_ring_init`, `psp_ring_cmd_submit`, `psp_cmd_submit_buf`, `acquire_psp_cmd_buf`, `release_psp_cmd_buf`, `psp_wait_for`, and `psp_wait_for_spirom_update`.
- Firmware loading: `psp_init_sos_microcode`, `psp_init_asd_microcode`, `psp_init_toc_microcode`, `psp_init_ta_microcode`, `psp_init_cap_microcode`, `psp_execute_ip_fw_load`, `psp_load_fw_list`, `psp_load_non_psp_fw`, `psp_load_fw`, and `amdgpu_psp_get_fw_type`.
- TMR/runtime reservation: `psp_tmr_init`, `psp_tmr_load`, `psp_tmr_unload`, `psp_update_fw_reservation`, `psp_get_fw_attestation_records_addr`, `psp_memory_partition`, and `psp_spatial_partition`.
- Trusted applications: generic `psp_ta_init_shared_buf`, `psp_ta_load`, `psp_ta_invoke`, `psp_ta_unload`, plus ASD, XGMI, RAS, HDCP, DTM, RAP, and Secure Display initialize/invoke/terminate paths.
- Firmware flashing/debug: USB-C PD sysfs attribute, IFWI/VBIOS flash bin attributes, SPI ROM debugfs dump, and `amdgpu_flash_attr_group`.
- Static IP block descriptors cover PSP versions 3.1, 10.0, 11.0, 11.0.8, 12.0, 13.0, 13.0.4, 14.0, 15.0, and 15.0.8.

## Control flow

Early init selects a version-specific `psp_funcs` table by MP0 IP version, sets autoload and boot-time TMR flags, enables supported firmware update features, checks PMFW centralized C-state management, and initializes microcode descriptors. SR-IOV VFs use a reduced microcode path.

Software init allocates the shared command structure, reads PSP runtime database entries for boot config and SCPM state, optionally performs memory training, and allocates the firmware private buffer, fence buffer, and command buffer as kernel BOs. Software fini releases firmware blobs, shared TA buffers, ring memory, and kernel BOs.

Hardware init initializes the firmware BO, then calls `psp_load_fw`. That path initializes or reuses the PSP ring, loads bootloader-stage PSP components, creates the KM ring, updates firmware VRAM reservations, initializes/loads TMR, loads SMU and other IP firmware through PSP, starts RLC autoload where appropriate, loads ASD/RL, and initializes optional TAs.

Command submission copies a prepared `psp_gfx_cmd_resp` into the command BO, queues a ring frame with command and fence GPU addresses, waits for the fence value to appear in the fence buffer, handles timeout/RAS interrupt/SR-IOV unsupported cases, and copies response status back to the caller.

Suspend tears down XGMI/TA/ASD/TMR state and stops the ring. Resume reruns memory training and the firmware/TMR/non-PSP/TA initialization sequence. Hardware fini unloads TAs and TMR and destroys the ring.

## Dependencies

- Version-specific PSP backends: `psp_v3_1`, `psp_v10_0`, `psp_v11_0`, `psp_v11_0_8`, `psp_v12_0`, `psp_v13_0`, `psp_v13_0_4`, `psp_v14_0`, `psp_v15_0`, and `psp_v15_0_8`.
- AMDGPU BO allocation/mapping helpers for command, fence, TMR, firmware, flash, and TA shared buffers.
- AMDGPU firmware core, ucode package headers, and firmware BO management.
- PSP firmware interface headers (`psp_gfx_if.h`) and TA interface headers for XGMI, RAS, RAP, and Secure Display.
- RAS, XGMI hive, atom firmware boot config, SMU/DPM, SR-IOV virtualization, runpm/BACO, debugfs, and sysfs infrastructure.

## Integration points

- Registered as an AMDGPU IP block via `psp_ip_funcs` and version descriptors.
- Firmware loading for many non-PSP IP blocks is routed through `psp_execute_ip_fw_load`.
- RAS, XGMI, HDCP, DTM, RAP, and Secure Display subsystems call exported TA helpers.
- GPU reset uses `psp_gpu_reset`, which delegates to the selected version backend's mode1 reset.
- Flash sysfs/debugfs interfaces expose PSP-mediated USB-C PD firmware update, IFWI update/status, and SPI ROM dump.
- `amdgpu_psp_tos_reload_needed`, RAS capability queries, partitioning, and SQ perfmon configuration are service APIs for other AMDGPU subsystems.

## Risks

- Firmware load order is ASIC- and feature-dependent; PMFW centralized C-state management changes the SMU/TMR/non-PSP order.
- Command submission uses a shared command buffer protected by `psp->mutex`; callers that bypass the acquire/release pattern can corrupt in-flight commands.
- Timeout handling treats initialization warnings differently from hard failures except in SR-IOV or timeout cases, so changing status handling can alter boot success.
- Many paths special-case SR-IOV, APU, runpm BACO/BAMACO, XGMI migration, boot-time TMR, and display-harvested devices.
- TA shared buffers and mutexes must be initialized/freed consistently; failed TA initialization can leave contexts partially initialized.
- Firmware package parsing depends on header versions, descriptor counts, offsets, and endian conversion; mistakes can point PSP at invalid firmware ranges.
- Sysfs/debugfs flash paths allocate large buffers and issue privileged PSP operations; size checks and serialization are important.

## Test/build signals

- Build coverage requires AMDGPU PSP backends, firmware headers, TA interface headers, RAS/XGMI/Secure Display support, and optional debugfs/sysfs support.
- Runtime boot logs should show PSP firmware load success or precise failures such as bootloader component, ring, TMR, non-PSP firmware, or TA initialization errors.
- Validation should cover cold boot, suspend/resume, GPU reset, SR-IOV VF reset, runpm BACO/BAMACO, XGMI multi-node systems, TA optional firmware absence, firmware autoload, and flash/debugfs interfaces.
- Debug signals include PSP command failure warnings with command names/status, RAS warnings, TMR reservation logs, PMU/SPIROM sysfs/debugfs file visibility, and fallback to direct firmware load on `psp_hw_init` failure.
