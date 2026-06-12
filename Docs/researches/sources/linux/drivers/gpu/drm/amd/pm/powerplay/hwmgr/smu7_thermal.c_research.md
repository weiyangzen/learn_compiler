# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu7_thermal.c

## Purpose

This file implements SMU7 thermal and fan-control operations. It reads temperatures, exposes PWM and RPM fan controls, switches the fan between default, static, and SMC-controlled modes, configures thermal alert thresholds, and starts or stops the thermal controller used by the PowerPlay hardware manager.

## Important APIs/Data Structures

- Fan information is read from `hwmgr->thermal_controller.fanInfo` and `advanceFanControlParameters`, including no-fan detection, tachometer pulses per revolution, RPM limits, max PWM/RPM values, target temperature, and Zero RPM support.
- Runtime state in `struct pp_hwmgr` includes `fan_ctrl_is_in_default_mode`, saved `fan_ctrl_default_mode`, saved `tmin`, and `fan_ctrl_enabled`.
- Public functions include fan speed query/set/reset helpers, SMC fan-control start/stop, temperature readout, alert disable, controller start, controller stop, and controller uninitialize.
- Register access uses `PHM_READ_VFPF_INDIRECT_FIELD` and `PHM_WRITE_VFPF_INDIRECT_FIELD` for SMC indirect fields such as `CG_FDO_CTRL1`, `CG_THERMAL_STATUS`, `CG_TACH_STATUS`, `CG_FDO_CTRL2`, `CG_TACH_CTRL`, `CG_MULT_THERMAL_STATUS`, and `CG_THERMAL_INT`.

## Control Flow

- `smu7_fan_ctrl_get_fan_speed_info` reports percent support unless no fan is present. RPM support is conditional on `PHM_PlatformCaps_FanSpeedInTableIsRPM` and a nonzero tachometer pulse count.
- PWM reads convert hardware duty against `FMAX_DUTY100` into a 0 to 255 value. RPM reads use `TACH_PERIOD` plus the ASIC crystal clock to derive revolutions per minute.
- `smu7_fan_ctrl_set_static_mode` saves the original fan mode and `TMIN` the first time it leaves default mode, clears `TMIN`, then writes the requested PWM mode. `smu7_fan_ctrl_set_default_mode` restores the saved values.
- PWM and RPM setters stop microcode fan control when needed, convert user units into hardware duty or tach target period, write the target register field, then place fan control in static percent or static RPM mode.
- `smu7_fan_ctrl_start_smc_fan_control` chooses fuzzy or table SMC fan control based on platform caps, programs max fan output, optionally sets the target temperature, and enables Zero RPM on supported Polaris parts.
- `smu7_start_thermal_controller` initializes tachometer response settings, programs low/high thermal alert thresholds, enables alerts, enables thermal AVFS, uploads the fan table, and starts SMC fan control.
- Stop paths disable thermal alerts and restore default fan mode when a fan exists.

## Dependencies

- The file depends on `smu7_thermal.h`, `smu7_hwmgr.h`, and `smu7_common.h` for constants, platform caps, register macros, and SMU message definitions.
- It uses `<asm/div64.h>` for 64-bit division in PWM duty calculations.
- SMU communication is performed through `smum_send_msg_to_smc`, `smum_send_msg_to_smc_with_parameter`, `smum_thermal_avfs_enable`, and `smum_thermal_setup_fan_table`.
- Clock conversion for RPM depends on `amdgpu_asic_get_xclk`.

## Integration Points

- Higher-level hardware-manager callbacks use this file to satisfy fan-control sysfs requests, thermal sensor reads, and thermal-controller lifecycle operations.
- The SMU firmware owns closed-loop fan behavior after `PPSMC_StartFanControl`; this file configures limits and target temperature around that firmware policy.
- Thermal interrupt configuration integrates with the SMC through `PPSMC_MSG_Thermal_Cntl_Enable` and `PPSMC_MSG_Thermal_Cntl_Disable`.
- The fan-table setup relies on prior thermal-controller table parsing in `hwmgr->thermal_controller`.

## Risks

- Fan mode transitions depend on correctly saving and restoring default mode only once. If `fan_ctrl_is_in_default_mode` is wrong, the driver can fail to restore firmware or BIOS fan policy.
- RPM math assumes valid tachometer periods and nonzero pulses per revolution. The code guards zero values, but bad firmware-reported RPM limits can still reject valid requests or accept unsafe ones.
- `smu7_fan_ctrl_start_smc_fan_control` sets `fan_ctrl_enabled = true` even if later SMC parameter updates fail, so callers should trust the returned error more than the flag.
- Thermal alert thresholds are clamped to hardware limits, and inverted ranges fail with `-EINVAL`. Incorrect units in callers would disable controller startup.
- Zero RPM enablement is chip and capability dependent. Enabling it with custom thermal management disabled is intentional but board-sensitive.

## Test/Build Signals

- Build signal: the file must compile with SMU7 thermal register definitions, SMC fan message IDs, and `PP_TEMPERATURE_UNITS_PER_CENTIGRADES`.
- Fan-read signal: no-fan boards should return `-ENODEV` for speed information and reads, while valid fans should expose percent and optionally RPM support.
- Fan-write signal: PWM writes should program `FDO_STATIC_DUTY`; RPM writes should program `TARGET_PERIOD`; reset should either restart SMC fan control or restore default register fields.
- Thermal signal: `smu7_start_thermal_controller` should return zero only after threshold programming, thermal alert enablement, thermal AVFS enablement, and fan-table setup complete.
