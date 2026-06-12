# Research: sources/linux/drivers/thermal/intel/thermal_interrupt.h

## Purpose
This header defines the shared interrupt-level contract for Intel thermal interrupt users. It declares core/package level constants, threshold callback pointers, HWP notification, and interrupt-status clearing.

## Important APIs/Data Structures
`CORE_LEVEL` and `PACKAGE_LEVEL` identify the MSR domain. Extern callback pointers are `platform_thermal_package_notify`, `platform_thermal_notify`, and `platform_thermal_package_rate_control`. Functions declared are `notify_hwp_interrupt()` and `thermal_clear_package_intr_status()`.

## Control Flow
There is no runtime control flow in the header. `therm_throt.c` defines the symbols, while package temperature and HFI-related code use them to integrate with the thermal interrupt path.

## Dependencies
It depends on x86 thermal interrupt implementation files for definitions and on callers using `__u64` MSR values consistently.

## Integration Points
`x86_pkg_temp_thermal.c` installs package threshold callbacks. `intel_hfi.c` uses `thermal_clear_package_intr_status()` to acknowledge HFI updates.

## Risks
Callback pointers are global and must be installed/cleared carefully by modules to avoid stale references. Rate-control behavior changes depending on whether the package callback reports that it handles rate control.

## Test/Build Signals
Build validation is successful inclusion by `therm_throt.c`, `intel_hfi.c`, and `x86_pkg_temp_thermal.c`. Runtime validation is indirect through threshold callback invocation and interrupt status clearing.
