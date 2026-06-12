# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu7_powertune.h

## Purpose

This header exposes the SMU7 PowerTune interface and local register constants used by the implementation. It lets other hardware-manager code enable CAC, configure DIDT, control power containment, and update package or overdrive TDP limits without depending on the large chip-specific register tables in the C file.

## Important APIs/Data Structures

- Public functions: `smu7_enable_smc_cac`, `smu7_disable_smc_cac`, `smu7_enable_power_containment`, `smu7_disable_power_containment`, `smu7_set_power_limit`, `smu7_power_control_set_level`, `smu7_enable_didt_config`, and `smu7_disable_didt_config`.
- DIDT field overrides define masks and shifts for unused/reserved bit fields in SQ, TD, and TCP control/tuning registers.
- `POWERCONTAINMENT_FEATURE_DTE`, `POWERCONTAINMENT_FEATURE_TDCLimit`, and `POWERCONTAINMENT_FEATURE_PkgPwrLimit` define the bit layout used by `struct smu7_hwmgr::power_containment_features`.
- The local `ixGC_CAC_CNTL` and DIDT register offset definitions identify selected indirect registers used by the PowerTune config tables.

## Control Flow

- The header itself has no runtime control flow. It establishes a callable API for the SMU7 hardware manager and declares feature-bit contracts that the C implementation sets and tests.
- Callers use `smu7_enable_didt_config` before enabling ramping-related PowerTune behavior and call `smu7_disable_didt_config` during shutdown or feature disable.
- CAC and power-containment functions are expected to be paired enable/disable operations. `smu7_set_power_limit` and `smu7_power_control_set_level` are follow-on controls after containment has been enabled.

## Dependencies

- This header assumes `struct pp_hwmgr`, `uint32_t`, and SMU7 register definitions are visible to compilation units that include it. The implementation includes `hwmgr.h` before this header, so the header itself does not include that dependency.
- The register constants are consumed by `smu7_powertune.c` tables and must match the indirect register spaces selected there.

## Integration Points

- SMU7 hardware-manager setup code can include this header to register PowerTune enable/disable hooks.
- Overdrive or sysfs-facing power-control code can call `smu7_power_control_set_level` and `smu7_set_power_limit` through the hardware-manager flow.
- The feature masks provide a compact handoff between firmware setup success and later limit updates or teardown.

## Risks

- The header declares `struct pp_hwmgr *` parameters without including its definition. Include order matters unless another included header has already declared or defined it.
- The include guard is `_SMU7_POWERTUNE_H`, but the closing comment refers to `DGPU_POWERTUNE_H`; this is cosmetic but can confuse readers.
- The DIDT mask constants cover fields named `UNUSED_0`. They are still used as real hardware masks, so changing them based on the names alone would be unsafe.
- Feature-bit values must stay synchronized with the implementation's tests. Reusing a bit would cause incorrect SMC disable or power-limit behavior.

## Test/Build Signals

- Build signal: all translation units including the header must have compatible declarations for `struct pp_hwmgr` and fixed-width integer types.
- Link signal: the eight declared functions must be provided by `smu7_powertune.c` when SMU7 PowerTune support is built.
- Runtime signal: a successful enable path should set the corresponding `POWERCONTAINMENT_FEATURE_*` bits so later calls such as `smu7_set_power_limit` actually send SMC updates.
