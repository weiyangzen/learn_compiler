# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_device.c

## Purpose

`amdgpu_device.c` is the central AMDGPU device lifecycle coordinator. It wires a PCI DRM device into AMDGPU's ASIC/IP-block model, runs early discovery, firmware/VBIOS parsing, software and hardware initialization, scheduler setup, late power/RAS setup, suspend/resume, teardown, GPU reset recovery, PCI error recovery, and several low-level device utility APIs.

The file is not an IP implementation itself. Its main job is orchestration: it selects ASIC families and IP blocks, calls each block's callback table in the correct order, coordinates global subsystems such as KFD, RAS, XGMI, TTM, fences, PM, sysfs, PCI state, and runtime power management, and preserves driver invariants during failure and reset paths.

## Important APIs And Data Structures

Major exported or externally visible APIs include:

- Device lifecycle: `amdgpu_device_init`, `amdgpu_device_fini_hw`, `amdgpu_device_fini_sw`.
- Power transitions: `amdgpu_device_prepare`, `amdgpu_device_complete`, `amdgpu_device_suspend`, `amdgpu_device_resume`.
- Reset/recovery: `amdgpu_device_gpu_recover`, `amdgpu_device_pre_asic_reset`, `amdgpu_do_asic_reset`, `amdgpu_device_reinit_after_reset`, `amdgpu_device_mode1_reset`, `amdgpu_device_link_reset`, `amdgpu_device_pci_reset`, `amdgpu_device_pci_config_reset`.
- PCI AER hooks: `amdgpu_pci_error_detected`, `amdgpu_pci_mmio_enabled`, `amdgpu_pci_slot_reset`, `amdgpu_pci_resume`.
- Power/runtime capability helpers: `amdgpu_device_supports_px`, `amdgpu_device_supports_boco`, `amdgpu_device_supports_baco`, `amdgpu_device_detect_runtime_pm_mode`, `amdgpu_device_supports_smart_shift`, `amdgpu_device_should_use_aspm`.
- Display capability helpers: `amdgpu_device_asic_has_dc_support`, `amdgpu_device_has_dc_support`, `amdgpu_device_has_display_hardware`, `amdgpu_device_set_sriov_virtual_display`.
- Memory/register helpers: `amdgpu_device_mm_access`, `amdgpu_device_aper_access`, `amdgpu_device_vram_access`, `amdgpu_device_program_register_sequence`, `amdgpu_device_flush_hdp`, `amdgpu_device_invalidate_hdp`, `amdgpu_device_skip_hw_access`.
- Writeback and reset-mask helpers: `amdgpu_device_wb_get`, `amdgpu_device_wb_free`, `amdgpu_get_soft_full_reset_mask`, `amdgpu_show_reset_mask`.
- PCI state and peer access: `amdgpu_device_cache_pci_state`, `amdgpu_device_load_pci_state`, `amdgpu_device_is_peer_accessible`.
- BACO and halt utilities: `amdgpu_device_baco_enter`, `amdgpu_device_baco_exit`, `amdgpu_device_halt`.
- Gang/isolation/UID helpers: `amdgpu_device_get_gang`, `amdgpu_device_switch_gang`, `amdgpu_device_enforce_isolation`, `amdgpu_device_set_uid`, `amdgpu_device_get_uid`.

Important data structures manipulated here include `struct amdgpu_device`, `struct amdgpu_ip_block`, `struct amdgpu_reset_context`, `struct amdgpu_hive_info`, `struct amdgpu_ring`, `struct drm_sched_init_args`, `struct amdgpu_uma_carveout_info`, `struct amdgpu_uid`, `struct amdgpu_isolation`, and global multi-GPU state such as `mgpu_info`.

The file defines `amdgpu_asic_name[]` and three init-level descriptors: `amdgpu_init_default`, `amdgpu_init_recovery`, and `amdgpu_init_minimal_xgmi`. `amdgpu_set_init_level` selects which IP-block mask should be considered hardware-initialized for normal boot, reset recovery, or minimal XGMI reset-on-init.

## Control Flow

Device initialization starts in `amdgpu_device_init`. It initializes core fields, locks, work items, fence contexts, isolation state, MMIO mappings, the reset domain, virtualization state, PCIe capability masks, module-parameter-derived settings, and default init level. It then runs `amdgpu_device_ip_early_init`, removes conflicting framebuffers for display-class devices, configures GMC/TMZ/noretry/atomics/doorbells, initializes reset handling, detects SR-IOV VBIOS capabilities, optionally resets or posts the ASIC, initializes BIOS clocks/I2C, brings up fences and DRM mode config, runs `amdgpu_device_ip_init`, initializes hardware fences, marks acceleration working, registers the GPU instance, runs late init, queues IB ring tests, initializes KFD/SVM support, creates sysfs/perf interfaces, caches PCI state, registers VGA switcheroo/VGA arbitration hooks, checks IOMMU mapping, and registers a PM notifier.

`amdgpu_device_ip_early_init` chooses the IP-block table using legacy SI/CIK/VI paths or IP discovery, establishes PX/PR3/runtime-PM-related flags, filters IP blocks through `amdgpu_ip_block_mask`, runs each block's `early_init`, parses GPU-info firmware, obtains and initializes VBIOS/ATOM data, initializes SR-IOV data exchange, initializes XGMI and UID state, and probes KFD when GFX is valid.

`amdgpu_device_ip_init` performs the main IP software/hardware bring-up. It initializes RAS, calls each valid block's `sw_init`, initializes COMMON and GMC early, allocates scratch/WB/CSA/seq64 resources around GMC, initializes IB pools and ucode BOs, runs phase-1 hardware init for COMMON/IH and SR-IOV PSP, loads PSP/SMU firmware, runs phase-2 hardware init for remaining blocks, initializes RAS recovery and XGMI reset-domain sharing, starts DRM schedulers for rings, enables TTM buffer functions, initializes KFD device state, gathers FRU info, and initializes CPER.

Late initialization in `amdgpu_device_ip_late_init` calls each hardware block's `late_init`, finalizes RAS late state, enables clock/power gating, records reset magic in VRAM, enables multi-GPU fan boost, applies passthrough/XGMI p-state handling, and marks blocks late-initialized. Teardown reverses these layers: `amdgpu_device_fini_hw` handles runtime/hardware shutdown, interrupt/fence/sysfs/RAS/TTM/IP hardware shutdown, and possible MMIO unmap on surprise removal; `amdgpu_device_fini_sw` tears down IP software state, fences, firmware, reset domains, BIOS/I2C, PMU, discovery, PCI saved state, isolation fences, and switcheroo/VGA registration.

Suspend is split. `amdgpu_device_prepare` evicts resources and lets IP blocks prepare. `amdgpu_device_suspend` marks suspend state, handles SR-IOV exclusive access, updates SmartShift, suspends DRM clients and RAS, calls IP suspend phase 1 for display blocks, suspends KFD/user queues, evicts VRAM, disables TTM buffer functions and hardware fences, then calls IP suspend phase 2 for non-display blocks. The unwind path resumes the exact subset already suspended. `amdgpu_device_resume` reacquires SR-IOV access, handles XGMI migration, reposts the ASIC if needed, runs IP resume phases with firmware loading in between, restores KFD/user queues, runs late init, flushes delayed IB tests, resumes clients/RAS, emits hotplug events, clears VRAM reset blocks, and updates SmartShift.

GPU recovery begins at `amdgpu_device_gpu_recover`. It yields to RAS recovery when appropriate, handles emergency restart policy, builds a single-device or XGMI-hive reset list, locks the hive and reset domain, calls RAS pre-reset, halts client/scheduler/KFD/userq activity, checks whether the guilty job already signaled, executes reset through `amdgpu_device_asic_reset`, restarts schedulers, resumes GPU-side clients, unlocks reset state, calls RAS post-reset, records reset status, and emits a DRM wedged recovery event on success. Bare-metal reset can use soft-reset callbacks or full ASIC reset, including parallel XGMI reset work. SR-IOV reset uses VF FLR/full-GPU access and an early/late IP reinit sequence.

PCI AER recovery mirrors the reset flow. `amdgpu_pci_error_detected` records channel state, prepares and halts affected devices for frozen channels, and requests a slot reset. `amdgpu_pci_slot_reset` waits for the device/vendor ID to reappear, restores PCI and switch state, verifies ASIC memory-size access, builds a reset context, and reuses `amdgpu_device_asic_reset`. `amdgpu_pci_resume` restarts schedulers and GPU clients and releases the reset lock.

## Dependencies

This file depends heavily on Linux PCI, PM, IOMMU, firmware, sysfs, workqueue, power-supply, suspend, and DRM helpers. It includes DRM atomic/client/probe helpers, task barriers, VGASwitcheroo/VGA arbitration, and PCI P2P DMA support.

Internal AMDGPU dependencies are broad: ASIC family setup (`si`, `cik`, `vi`, `soc15`, `nv`, IP discovery), VBIOS/ATOM firmware, ucode, PM/SMU/DPM, PSP, GMC/GART/TTM, doorbells, fences, rings/schedulers, KFD, RAS/RAS manager/CPER, XGMI, virtualization/SR-IOV, FRU EEPROM, reset handlers, coredumps, XCP partitioning, user queues, and HDP helpers.

Compile-time conditionals alter behavior for `CONFIG_DRM_AMDGPU_SI`, `CONFIG_DRM_AMDGPU_CIK`, `CONFIG_DRM_AMD_DC`, `CONFIG_X86`, `CONFIG_HSA_AMD_P2P`, `CONFIG_PM`, `CONFIG_PERF_EVENTS`, `CONFIG_DEBUG_FS`, `CONFIG_64BIT`, and `CONFIG_PHYS_ADDR_T_64BIT`.

## Integration Points

The file sits at the junction between the PCI DRM driver and all AMDGPU IP modules. Probe/remove paths rely on `amdgpu_device_init`, `amdgpu_device_fini_hw`, and `amdgpu_device_fini_sw`. PM core and runtime-PM paths call prepare/suspend/resume/complete. DRM clients, KMS hotplug, mode-config shutdown, and VGA switcheroo all integrate through this file.

IP implementations integrate through `adev->ip_blocks[i].version->funcs` callbacks: `early_init`, `sw_init`, `hw_init`, `late_init`, `suspend`, `resume`, `hw_fini`, `sw_fini`, `prepare_suspend`, `complete`, soft-reset callbacks, clock/power-gating callbacks, and diagnostic dump hooks.

Reset and reliability subsystems integrate deeply. RAS controls error-query readiness, bad-page recovery, poison/fatal-error behavior, coredumps, RMA status, EEPROM thresholds, and emergency restart. XGMI hives provide multi-device reset lists and shared reset domains. SR-IOV code provides full-GPU access, data exchange, FLR handling, MMIO protection, and VF error reporting.

Userspace-observable integration includes sysfs files for PCIe replay count, register state, board info, firmware/ucode, PM, FRU, XCP, and UMA carveout options. The file also updates DRM wedged events, KFD process suspension/resume, GPU scheduler state, and peer-access capability checks.

## Risks

Initialization ordering is the dominant risk. COMMON and GMC must come up before later allocations and block init; firmware loading must occur between hardware init phases; RAS bad-page reservation depends on SMU readiness for some ASICs; sysfs is intentionally delayed until after late init. Moving code across these boundaries can create subtle probe, reset, or suspend failures.

Reset paths are high risk because they interleave schedulers, fences, KFD, user queues, DRM clients, RAS, XGMI, SR-IOV, PCI state, display audio, and hardware IP callbacks. Missed lock ordering around hive locks and reset-domain semaphores can deadlock. Missing cleanup in an error path can leave schedulers stopped, RAS query disabled, MP1 state stale, full-GPU access unreleased, or `status.hw` flags inconsistent.

Hardware access must respect hot-unplug and reset state. `amdgpu_device_skip_hw_access` relies on `no_hw_access` and reset-domain locking assumptions; accessing MMIO after `amdgpu_device_halt` or surprise removal can crash. VRAM access helpers also require alignment and correct HDP flush/invalidate ordering.

Power management contains platform-specific quirks: BACO/BAMACO/BOCO/PX selection, ASPM quirks, S0ix skip rules, APUs with always-on PSP, display-audio runtime PM around resets, and PCI BAR resizing constraints. Changes here can regress particular ASIC/host combinations.

Global module parameters are normalized in `amdgpu_device_check_arguments` and then used across multiple devices. Any future mutation must consider multi-GPU systems. `amdgpu_lockup_timeout` is copied locally before `strsep` specifically to avoid corrupting the global parameter.

The file uses many optional callbacks and config-gated paths. Null checks, IP-block validity flags, and ASIC/IP-version guards are essential; omitting them can break older ASICs, SR-IOV VFs, APUs, or non-DC display builds.

## Test And Build Signals

Build coverage should include multiple kernel configs: SI/CIK enabled and disabled, DC enabled and disabled, X86 and non-X86, HSA P2P, PM, debugfs, perf events, 32-bit versus 64-bit where supported, and SR-IOV-capable builds. Important compile signals include callback signature mismatches, missing config guards, missing symbols from optional subsystems, and structure-field drift in `struct amdgpu_device`, `struct amdgpu_ip_block`, or reset/RAS/XGMI types.

Runtime smoke signals include successful driver probe/remove, `amdgpu_device_ip_init` completion, delayed IB ring tests, scheduler initialization for all rings, sysfs creation/removal, fence hardware init/fini, KFD init/resume, and clean `amdgpu_device_fini_hw`/`fini_sw` shutdown.

Suspend/resume validation should cover S3, S4, runtime PM, S0ix, PX/BOCO/BACO/BAMACO modes, APUs, dGPUs, and SR-IOV VFs. Reset validation should cover soft reset fallback, mode1/link/BACO reset methods, XGMI hive reset, RAS-triggered recovery, PCI AER slot reset, guilty-job already-signaled paths, VRAM-lost accounting, and recovery after failed IB tests.

User-visible test points include sysfs reads for `pcie_replay_count`, `reg_state`, `board_info`, UMA carveout files, firmware/PM nodes, reset-mask formatting, PCIe P2P accessibility, peer access on large-BAR systems, display hotplug after resume, and DRM wedged recovery event emission.
