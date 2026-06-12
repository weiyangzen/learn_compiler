# Research: sources/linux/drivers/pwm/pwm-lpss-platform.c

## Purpose
ACPI/platform wrapper for Intel LPSS PWM controllers. It maps platform resources, chooses board data from ACPI IDs, and delegates PWM registration to the shared LPSS core.

## Important APIs/Data Structures
- Uses `pwm_lpss_boardinfo` match data from ACPI IDs.
- Calls `devm_pwm_lpss_probe()` from the shared LPSS implementation.
- Handles PM driver flags for Cherry Trail/AML interactions via `other_devices_aml_touches_pwm_regs`.

## Control Flow
Probe obtains match data, maps MMIO resource 0, invokes shared LPSS probe, applies no-direct-complete/smart-suspend flags for affected platforms, sets runtime PM active, and enables devm runtime PM.

## Dependencies
Depends on platform device resources, ACPI match data, PM runtime, device properties, and `PWM_LPSS` namespace exports.

## Integration Points
ACPI IDs include `80860F09`, `80862288`, `80862289`, and `80865AC8`. The wrapper imports `PWM_LPSS` and shares the same core as the PCI wrapper.

## Risks
AML on some devices may touch PWM registers during graphics power transitions; missing driver flags can cause unexpected state restoration or battery drain. Incorrect match data changes timing and channel behavior. Runtime PM must align with core enable/disable calls.

## Test/Build Signals
Build with ACPI/platform PM and LPSS core. Runtime tests should cover ACPI match probing, affected Cherry Trail suspend/resume behavior, runtime PM enablement, and failure propagation from the shared probe.
