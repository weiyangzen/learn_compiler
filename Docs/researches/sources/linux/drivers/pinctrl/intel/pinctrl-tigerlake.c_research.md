# Research: sources/linux/drivers/pinctrl/intel/pinctrl-tigerlake.c

## Purpose
This file provides Intel Tiger Lake PCH pinctrl/GPIO descriptors for Tiger Lake-LP and Tiger Lake-H. It maps ACPI IDs to pin lists and community layouts consumed by the shared Intel pinctrl core.

## Important APIs/Data Structures
- `tgllp_pins` and `tglh_pins`: large `struct pinctrl_pin_desc` arrays defining LP and H pin names and numbers.
- `tgllp_community*_gpps` and `tglh_community*_gpps`: `struct intel_padgroup` arrays that map logical pin ranges to GPIO base numbers, including non-GPIO ranges marked with `INTEL_GPIO_BASE_NOMAP`.
- `tgllp_communities` and `tglh_communities`: `struct intel_community` arrays using Tiger Lake LP/H register offsets for pad ownership, locks, host software ownership, interrupt status, and interrupt enable.
- `tgllp_soc_data` and `tglh_soc_data`: selected by ACPI match data and passed to the shared core.

## Control Flow
The file registers a platform driver through `module_platform_driver()`. At probe time, `intel_pinctrl_probe_by_hid` uses the ACPI match table to retrieve either the LP or H SoC data. All operational control flow after matching is in the shared Intel pinctrl core; this file supplies the static pin and community maps.

## Dependencies
It depends on `pinctrl-intel.h`, Linux platform-driver and ACPI device matching, pinctrl descriptors, module infrastructure, and the shared Intel PM operations through `pm_sleep_ptr(&intel_pinctrl_pm_ops)`. It imports the `PINCTRL_INTEL` namespace.

## Integration Points
ACPI IDs `INT34C5` and `INTC1055` select Tiger Lake-LP data; `INT34C6` selects Tiger Lake-H. The community and padgroup tables drive GPIO numbering, interrupt handling, ownership checking, and suspend/resume behavior in the common Intel driver.

## Risks
Descriptor correctness is the main risk. Wrong GPIO bases, community start/end ranges, or `INTEL_GPIO_BASE_NOMAP` placement can break GPIO exposure or interrupt routing. Tiger Lake has many virtual GPIO and special-purpose ranges, so consumers may observe missing GPIO lines when ranges are intentionally unmapped. Since this file does not define explicit mux groups/functions, it relies on the common Intel path and firmware configuration rather than local function tables.

## Test/Build Signals
Build signals are successful compilation with the Intel pinctrl core and ACPI platform support. Runtime signals include correct ACPI binding, pinctrl/GPIO registration with expected line ranges, absent GPIO lines for NOMAP groups, interrupt delivery from mapped GPP pins, and PM resume preserving pad interrupt/ownership state.
