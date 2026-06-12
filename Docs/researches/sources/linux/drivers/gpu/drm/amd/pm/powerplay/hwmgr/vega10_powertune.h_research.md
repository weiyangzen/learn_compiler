# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_powertune.h

## Purpose

`vega10_powertune.h` declares the Vega10 power-tune interface shared between the Vega10 hardware manager and `vega10_powertune.c`. It defines the register-patch descriptors used by the implementation and exposes routines for DiDt configuration, power containment, SMC power-limit programming, and PowerControl adjustment.

## Important APIs and Data Structures

The public functions are `vega10_initialize_power_tune_defaults()`, `vega10_populate_bapm_parameters_in_dpm_table()`, `vega10_populate_pm_fuses()`, `vega10_enable_smc_cac()`, `vega10_enable_power_containment()`, `vega10_set_power_limit()`, `vega10_power_control_set_level()`, `vega10_disable_power_containment()`, `vega10_enable_didt_config()`, and `vega10_disable_didt_config()`.

`enum vega10_pt_config_reg_type` classifies generic power-tune register patch locations as MMR, SMC indirect, DIDT indirect, or cache. `enum vega10_didt_config_reg_type` narrows DiDt programming to DIDT, GC CAC, or SE CAC indirect spaces.

`struct vega10_pt_config_reg` carries offset, mask, shift, value, and register-space type for generic power-tune patches. `struct vega10_didt_config_reg` carries the same offset/mask/shift/value tuple for the DiDt-specific tables in the C file. `struct vega10_pt_defaults` captures default SVI/load-line, TDC, and DTE knobs.

The power containment feature masks are `POWERCONTAINMENT_FEATURE_DTE`, `POWERCONTAINMENT_FEATURE_TDCLimit`, and `POWERCONTAINMENT_FEATURE_PkgPwrLimit`.

## Control Flow

This header contains no executable control flow. It defines the contract used by callers that first populate PPT-derived power data, then initialize SMC defaults, enable containment features, set user or default power limits, and optionally enable or disable DiDt according to registry and SMU feature state.

The function grouping implies the expected lifecycle: populate fuse/BAPM-related data, initialize power-tune defaults, enable containment, adjust limits or PowerControl at runtime, and disable containment or DiDt during teardown or feature transitions.

## Dependencies

The header references `struct pp_hwmgr` without including its definition directly in this file. It is therefore intended to be included in source files where the PowerPlay hardware-manager type is already available or where another included header provides it.

The enum and struct layouts are consumed by `vega10_powertune.c`; the prototypes are consumed by the Vega10 hwmgr and related PowerPlay modules.

## Integration Points

The main integration point is the generic `pp_hwmgr` pointer passed to every exported function. Through that pointer, the implementation reaches backend Vega10 state, platform capabilities, PPT data, SMC state tables, and device register access.

The register descriptor structs are local integration contracts between this header and the static configuration tables in `vega10_powertune.c`. Their `mask` and `shift` fields encode the read-modify-write behavior used by the programming helpers.

## Risks

The header declares several functions that are not implemented in the listed `vega10_powertune.c` body. Build correctness depends on those symbols being provided elsewhere in the Vega10 PowerPlay build or not referenced for this configuration.

The generic and DiDt register descriptor structs are easy to confuse because they share similar fields but use different enum spaces. Passing a table to the wrong helper would target the wrong register aperture.

The feature masks are raw bits. Callers must keep them synchronized with the firmware feature policy that actually interprets DTE, TDC, and package power tracking.

## Test and Build Signals

Build validation should catch missing `struct pp_hwmgr` visibility, mismatched function prototypes, and unresolved declarations such as the BAPM/fuse/CAC helpers.

Runtime signals come from the C implementation: SMC table defaults should match PPT values, package power limit messages should be accepted, PowerControl should update firmware percentage, and DiDt enable/disable should track `GNLD_DIDT` state.
