# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/inc/pp_thermal.h

## Purpose

`pp_thermal.h` defines default SMU7 thermal policy ranges and CTF offset constants. It gives PowerPlay thermal code reusable temperature bounds expressed through `struct PP_TemperatureRange`.

## Important APIs/data structures

- `SMU7ThermalWithDelayPolicy[]` is a two-entry `PP_TemperatureRange` array marked `__maybe_unused`.
- `SMU7ThermalPolicy[]` is another two-entry `PP_TemperatureRange` array with the same visible limits.
- Each policy entry initializes edge, hotspot, and memory min/critical/emergency style fields from `PP_TemperatureRange`; the omitted final `sw_ctf_threshold` field defaults to zero.
- `CTF_OFFSET_EDGE`, `CTF_OFFSET_HOTSPOT`, and `CTF_OFFSET_HBM` are all defined as `5`.

## Control flow

The header has no functions. Thermal setup code can select one of the policy arrays and pass a range into hardware-manager thermal callbacks. The two-entry arrays appear to represent low/default and high/emergency bounds, with values in thousandths of degrees Celsius as defined in `power_state.h`.

## Dependencies

The header includes `power_state.h` for `struct PP_TemperatureRange`. It also relies on the kernel `__maybe_unused` annotation being defined by the include context.

## Integration points

The arrays integrate with SMU7-era hardware-manager thermal setup and with callback surfaces in `hwmgr.h`, such as `start_thermal_controller` and `get_thermal_temperature_range`. The CTF offsets are likely applied when deriving software or firmware critical-temperature thresholds from edge, hotspot, or HBM limits.

## Risks

The arrays initialize nine fields while `PP_TemperatureRange` contains ten, so `sw_ctf_threshold` is implicitly zero; this may be intentional but should be remembered by consumers. The minimum value `-273150` is an absolute-zero sentinel in millidegrees Celsius, not a realistic operating lower bound. The two policy arrays currently have identical values in this file, so code that expects a delayed policy distinction must derive it elsewhere.

## Test/build signals

Compile signals include successful inclusion of `power_state.h` and acceptance of the partial aggregate initializers. Runtime signals include thermal range retrieval matching the expected 99 C and 120 C style thresholds, correct CTF offset application, and no unexpected software CTF triggers from the zero default field.
