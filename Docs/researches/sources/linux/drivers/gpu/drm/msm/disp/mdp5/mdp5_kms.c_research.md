# Research: sources/linux/drivers/gpu/drm/msm/disp/mdp5/mdp5_kms.c

## Purpose
`mdp5_kms.c` is the platform and KMS bring-up file for the Qualcomm MSM MDP5 display engine. It probes the MDP5 device, maps registers, acquires clocks and interconnect bandwidth, initializes hardware configuration data, creates shared atomic private state, constructs source pipes, layer mixers, display interfaces, encoders, planes, and CRTCs, and wires MDP5 into the generic `msm_kms` callback table.

## Important APIs/Data Structures
The file implements `msm_mdp_register()` and `msm_mdp_unregister()` for platform-driver registration, plus the `mdp5_driver` probe/remove/runtime-PM hooks. `mdp5_kms_init()` is the top-level KMS init entry passed to `msm_drv_probe()`. The `kms_funcs` callback table binds hardware init, IRQ, vblank, commit, wait, and destroy callbacks into `mdp_kms`/`msm_kms`. The file also owns `mdp5_global_state` private-object helpers: `mdp5_get_existing_global_state()`, `mdp5_get_global_state()`, duplicate/create/destroy/print functions, and the `drm_private_state_funcs` table. Hardware construction helpers include `construct_pipes()`, `hwpipe_init()`, `hwmixer_init()`, `interface_init()`, and `modeset_init_intf()`.

## Control Flow
Probe first rejects devices that should not bind, allocates `struct mdp5_kms`, configures interconnect paths, initializes the resource lock, maps `mdp_phys`, obtains mandatory and optional clocks, fetches the IRQ, and calls `msm_drv_probe()` with `mdp5_kms_init()`. KMS init calls `mdp5_init()`, initializes the base MDP KMS object, disables any bootloader-left timing engines before IOMMU attach, initializes the VM, then builds DRM modeset objects. `mdp5_init()` sets an initial core clock rate, enables runtime PM, reads the hardware revision, initializes configuration, optional SMP, CTL manager, pipes, mixers, and interfaces. Runtime resume/suspend call `mdp5_enable()`/`mdp5_disable()` to prepare or unprepare clocks. Atomic commit preparation and completion delegate SMP programming to `mdp5_smp_prepare_commit()` and `mdp5_smp_complete_commit()`, while flush waiting loops over affected CRTCs.

## Dependencies
This file depends on Linux platform driver, runtime PM, clock, interconnect, IRQ, and device-tree infrastructure. DRM dependencies include atomic private objects, vblank, debugfs, encoders, planes, CRTCs, and mode config. Internal dependencies include `msm_drv`, `msm_gem`, `msm_mmu`, `mdp_kms`, `mdp5_cfg`, `mdp5_ctl`, `mdp5_smp`, `mdp5_pipe`, `mdp5_mixer`, CRTC/encoder/plane helpers, HDMI, and DSI initialization.

## Integration Points
The file is the MDP5 bridge between the platform device and DRM's modeset object graph. It provides the `msm_kms` implementation used by the common DRM driver, creates encoders for HDMI and DSI interfaces, delegates connector-specific setup to `msm_hdmi_modeset_init()` and `msm_dsi_modeset_init()`, and exposes MDP5 global resource state used by pipe, mixer, and SMP allocation. It also participates in PM through `msm_kms_pm_prepare`, `msm_kms_pm_complete`, runtime PM, and `msm_kms_shutdown`.

## Risks
Clock sequencing and runtime-PM balance are high risk because `mdp5_read()`/`mdp5_write()` warn if the engine is not enabled. Hardware revision and configuration detection gate all later resource construction. Modeset initialization assumes encoder count and mixer count are compatible and assigns the first planes as primary planes. Error paths call `mdp5_kms_destroy()`/`mdp5_destroy()`, so partially initialized fields must tolerate cleanup. The file also documents unknown downstream "golden register" writes that are intentionally not programmed; platforms relying on bootloader defaults may be fragile.

## Test/Build Signals
Build coverage should include `CONFIG_DRM_MSM` with MDP5 enabled, HDMI/DSI combinations, optional interconnect, and optional clocks. Runtime signals include successful probe logs with MDP5 version, no `WARN_ON(enable_count <= 0)` from register access, successful modeset object creation, clean suspend/resume, vblank IRQ delivery, and successful atomic commits using SMP and non-SMP configurations.
