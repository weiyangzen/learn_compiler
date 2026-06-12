# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/hwmgr.c

## Purpose

`hwmgr.c` initializes and drives the legacy PowerPlay hardware-manager layer. It selects SMU and hwmgr backends by ASIC family/chip, sets default and chip-specific platform capabilities, initializes hardware DPM, handles suspend/resume, and dispatches high-level power-management tasks.

## Important APIs/data structures

- `hwmgr_early_init()` sets defaults and selects `smumgr_funcs`, table versions, feature masks, OverDrive policy, and chip-specific function pointers.
- `hwmgr_sw_init()`/`hwmgr_sw_fini()` initialize and tear down SMU-manager backend software state.
- `hwmgr_hw_init()`/`hwmgr_hw_fini()` initialize PP tables, backend state, power-state tables, ASIC setup, DPM, thermal control, and performance states.
- `hwmgr_suspend()`/`hwmgr_resume()` manage DPM state around power transitions.
- `hwmgr_handle_task()` handles display config changes, user state selection, complete init, and readjust power state tasks.
- Static capability helpers set default, user-requested, and ASIC-specific `platformCaps`.

## Control flow

Early init establishes baseline fields, default DPM levels, fan mode, workload priority ordering, and capability flags. It switches by `chip_family` and `chip_id` to assign the correct SMU backend and hwmgr initialization path, while masking unsupported features such as GFXOFF, VBI time, UVD handshake, or MCLK DPM quirks. Hardware init enables PM only when global DPM and VF policy permit it, initializes PP tables and backend state, builds power-state tables, sets up ASIC/DPM/thermal control, and marks `adev->pm.dpm_enabled` true. Failure unwinds backend and PP table state. Task handling translates external tasks into `phm_*` and `psm_*` operations.

## Dependencies

The file depends on chip-specific SMU function tables (`ci_smu_funcs`, `fiji_smu_funcs`, `polaris10_smu_funcs`, Vega/Raven variants), hwmgr initialization functions such as `smu7_init_function_pointers()` and Vega hwmgr init functions, power-state manager APIs in `pp_psm.h`, ACPI PCIe performance request support, SR-IOV helpers, and AMDGPU device/chip IDs.

## Integration points

`amd_powerplay.c` calls this file for all PowerPlay lifecycle and task operations. Backend hwmgr files consume the initialized `pp_hwmgr` fields and callback tables. Capability decisions here affect later `hardwaremanager.c` wrapper behavior, PowerTune/thermal features, OverDrive availability, and sysfs/DC-visible PM behavior.

## Risks

ASIC selection is dense and feature-mask side effects are easy to regress. The Bonaire quirk disables MCLK DPM based on subsystem vendor or device ID, so changing it can affect known unstable systems. `hwmgr_hw_fini()` and suspend paths skip work for VFs/non-enabled PM; backend code must tolerate partial initialization. Several init steps are ordered for firmware and table dependencies, and changing the order can leave DPM enabled without thermal or performance-state setup.

## Test/build signals

Build signals include all external backend symbols resolving from the hwmgr Makefile. Runtime signals include successful early/sw/hw init across supported chip families, correct feature masks, `adev->pm.dpm_enabled` becoming true only after full init, clean suspend/resume, and successful display/user/performance-state task dispatch.
