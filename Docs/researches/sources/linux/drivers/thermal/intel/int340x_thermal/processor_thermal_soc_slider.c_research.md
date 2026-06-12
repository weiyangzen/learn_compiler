# Research: sources/linux/drivers/thermal/intel/int340x_thermal/processor_thermal_soc_slider.c

## Purpose
This module connects processor thermal SoC power-efficiency slider MMIO state to the Linux platform profile interface. It maps platform profiles to SoC firmware slider values and preserves the register across suspend/resume.

## Important APIs/Data Structures
The slider register is at MMIO offset `0x5B38`. The low three bits hold the slider, bit 7 enables firmware processing, and bits 6:4 hold an optional offset. `slider_values[]` maps performance, balanced, and powersave preferences. Module parameters `slider_balance` and `slider_offset` tune the balanced value and firmware auto-adjust range. Exported APIs are add/suspend/resume helpers.

## Control Flow
Module parameter setters validate and store default balanced/offset values under `slider_param_lock`. `proc_thermal_soc_power_slider_add()` programs the balanced profile and registers a platform profile provider. Platform profile set converts the requested profile to a slider value, updates the current balanced value from the module parameter, programs enable/slider/offset bits, and writes the MMIO register. Get reads the register and maps the slider back to a platform profile.

## Dependencies
The code depends on the platform profile subsystem, PCI-managed device registration, bitfield helpers, and processor thermal MMIO mapping.

## Integration Points
It is selected by `PROC_THERMAL_FEATURE_SOC_POWER_SLIDER` in newer PCI feature masks. User space interacts through the generic platform profile interface rather than custom thermal sysfs.

## Risks
The saved suspend register is static and not per device. The balanced module parameter is stored separately from `slider_values[]` until the next profile set. Unsupported firmware slider values make profile get return `-EOPNOTSUPP`.

## Test/Build Signals
Runtime signals include a platform profile provider named `SoC Power Slider`, profile changes updating MMIO bits, valid module parameter bounds, and suspend/resume restoring the saved register value.
