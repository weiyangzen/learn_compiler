# Research: sources/linux/drivers/media/i2c/ccs/ccs-quirk.c

## Purpose

`ccs-quirk.c` implements sensor-specific workarounds for known SMIA/SMIA++ modules that deviate from the generic CCS behavior. The quirks adjust unreadable or incorrect limits, write manufacturer-specific register sequences after power-on, modify stream transitions, and tweak PLL assumptions.

## Important APIs/Data Structures

- Exported quirk descriptors: `smiapp_jt8ew9_quirk`, `smiapp_imx125es_quirk`, `smiapp_jt8ev1_quirk`, and `smiapp_tcm8500md_quirk`.
- Helper `ccs_write_addr_8s()` writes arrays of `struct ccs_reg_8` register/value pairs.
- Per-sensor callback implementations include `*_limits`, `*_post_poweron`, `jt8ev1_pre_streamon`, `jt8ev1_post_streamoff`, and `jt8ev1_init`.
- Uses `ccs_replace_limit()` to patch logical limits such as gain range, geometry max, minimum line blanking, and minimum PLL input clock.

## Control Flow

- `ccs-core.c` identifies a known module and stores the matching `struct ccs_quirk` in `sensor->minfo.quirk`.
- During probe, `ccs_call_quirk(sensor, limits)` applies limit replacements after generic limit reads.
- During power-on, `post_poweron` writes sensor-specific register sequences.
- During stream start/stop, JT8EV1 hooks write workaround registers before streaming and after software standby.
- During quirk init, JT8EV1 sets PLL flags and lane counts to match its lane-speed model.

## Dependencies

- Includes `ccs.h` for sensor state, register helpers, PLL flags, and quirk declarations.
- Includes `ccs-limits.h` for logical limit IDs.
- Uses Linux delay APIs for the JT8EV1 stream-off wait.
- Depends on `ccs_write_addr()` and `ccs_replace_limit()` from the core/register-access path.

## Integration Points

- Quirk descriptors are referenced by `ccs_module_idents[]` in `ccs-core.c`.
- Register sequences are applied through the same write path as generic driver writes, so register-access quirks would also affect them if present.
- Limit patches alter downstream control ranges, geometry constraints, PLL calculation limits, and stream timing.
- JT8EV1 PLL changes feed `ccs_pll_try()` and `ccs_pll_configure()` through `sensor->pll`.

## Risks

- Register sequences contain many undocumented manufacturer-specific values; changes are difficult to validate without hardware.
- Some comments explicitly state that values were taken from prior versions and are not fully understood.
- Ext-clock-specific JT8EV1 handling only has a 9.6 MHz special case; other clocks log a warning and continue without those MSRs.
- Quirk limit replacements bypass hardware-reported values, so incorrect module identification can silently configure the wrong sensor behavior.

## Test/Build Signals

- Build signal is successful linking of exported quirk descriptors referenced from `ccs-core.c`.
- Runtime signals include correct module identification, successful post-power register writes, no quirk error logs, and stable stream start/stop on affected hardware.
- Hardware regression testing should cover JT8EW9 gain behavior, JT8EV1 fast standby and PLL operation, IMX125ES power-on behavior, and TCM8500MD PLL constraints.
