# Research: sources/linux/drivers/pinctrl/intel/pinctrl-cedarfork.c

## Purpose
This file describes the Intel Cedar Fork PCH pinctrl/GPIO layout for the shared Intel pinctrl core. It is primarily a static descriptor driver for West and East Cedar Fork communities.

## Important APIs/Data Structures
`CDF_PAD_OWN`, `CDF_PADCFGLOCK`, `CDF_HOSTSW_OWN`, `CDF_GPI_IS`, and `CDF_GPI_IE` define Cedar Fork register offsets. `CDF_COMMUNITY()` wraps `INTEL_COMMUNITY_GPPS()`. `cdf_pins[]` lists pad names across WEST and EAST groups. `cdf_community0_gpps[]`, `cdf_community1_gpps[]`, `cdf_communities[]`, and `cdf_soc_data` describe padgroup ranges and GPIO bases.

## Control Flow
`subsys_initcall(cdf_pinctrl_init)` registers the platform driver, and `module_exit()` unregisters it for module unload. ACPI ID `INTC3001` maps to `cdf_soc_data`. Probe is delegated to `intel_pinctrl_probe_by_hid`, so local code does not implement pin operations.

## Dependencies
The file depends on `pinctrl-intel.h`, ACPI/platform/module support, PM helpers, and the shared Intel pinctrl namespace. Runtime PM uses `intel_pinctrl_pm_ops`.

## Integration Points
The integration surface is ACPI HID `INTC3001`. The shared Intel core uses the Cedar Fork pin and community tables to register GPIO ranges, pinctrl descriptors, IRQ handling, and suspend/resume behavior.

## Risks
The pad list is long and covers many similarly named West/East subgroups, making range-boundary errors the most likely defect. Community and GPIO-base values must match firmware/hardware expectations. This file does not define mux groups/functions, so any peripheral muxing support depends on generic GPIO/pad behavior rather than named function groups.

## Test/Build Signals
Build signal is successful `CONFIG_PINCTRL_CEDARFORK` compilation and namespace import. Runtime signals include ACPI binding to `cedarfork-pinctrl`, successful shared-core probe, correct West/East GPIO ranges, and PM restore through the shared Intel PM ops.
