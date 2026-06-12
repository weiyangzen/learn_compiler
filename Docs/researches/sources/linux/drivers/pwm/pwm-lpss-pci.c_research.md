# Research: sources/linux/drivers/pwm/pwm-lpss-pci.c

## Purpose
PCI bus wrapper for Intel Low Power Subsystem PWM controllers. It maps the PCI BAR and delegates the actual PWM implementation to the shared LPSS core.

## Important APIs/Data Structures
- Uses `pwm_lpss_boardinfo` pointers stored in PCI ID `driver_data`.
- Calls `devm_pwm_lpss_probe()` from `pwm-lpss.c` to allocate/register the PWM chip.
- PCI ID table covers BayTrail, Braswell, Broxton, Tangier, and related device IDs.

## Control Flow
Probe enables the PCI device with pcim, maps BAR 0 as `pwm-lpss`, selects boardinfo from the matched ID, invokes the shared LPSS probe, then allows runtime PM. Remove forbids runtime PM and synchronously resumes the device.

## Dependencies
Depends on PCI core, runtime PM, and the exported `PWM_LPSS` namespace symbols from the shared LPSS module/header.

## Integration Points
Imports namespace `PWM_LPSS` and is paired with `pwm-lpss.c`/`pwm-lpss.h`. Consumers never see this wrapper directly; they see the PWM chip registered by the common core.

## Risks
Wrong ID-to-boardinfo mapping changes clock rate, channel count, or bypass behavior. Runtime PM state must be consistent with the shared core's per-PWM enable/disable calls. BAR mapping failures prevent probe.

## Test/Build Signals
Build requires PCI, PM runtime, and the LPSS core module. Runtime tests should validate each PCI ID, BAR mapping, runtime suspend/resume after enable/disable, and module namespace imports.
