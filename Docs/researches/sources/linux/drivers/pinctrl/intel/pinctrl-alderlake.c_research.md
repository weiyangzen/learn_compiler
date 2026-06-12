# Research: sources/linux/drivers/pinctrl/intel/pinctrl-alderlake.c

## Purpose
This file describes Intel Alder Lake-family PCH GPIO/pinctrl hardware for the shared Intel pinctrl core. It covers Alder Lake-N and Alder Lake-S style layouts, also reused by listed ACPI IDs for related Raptor Lake/Twin Lake variants.

## Important APIs/Data Structures
Register offset macros define ADL-N and ADL-S community layouts: `PAD_OWN`, `PADCFGLOCK`, `HOSTSW_OWN`, `GPI_IS`, and `GPI_IE`. `ADL_N_COMMUNITY()` and `ADL_S_COMMUNITY()` wrap `INTEL_COMMUNITY_GPPS()`. The main data structures are `adln_pins[]`, `adls_pins[]`, `adln_community*_gpps[]`, `adls_community*_gpps[]`, `adln_soc_data`, and `adls_soc_data`.

## Control Flow
The file has no local pin operation functions. ACPI matching in `adl_pinctrl_acpi_match[]` maps hardware IDs such as `INTC1056`, `INTC1057`, and `INTC1085` to the appropriate `intel_pinctrl_soc_data`. `module_platform_driver()` registers `adl_pinctrl_driver`, whose probe is `intel_pinctrl_probe_by_hid`.

## Dependencies
It depends on the shared Intel pinctrl implementation and definitions in `pinctrl-intel.h`, plus platform, ACPI match, module, and PM support. Power management is delegated to `intel_pinctrl_pm_ops`.

## Integration Points
The integration surface is ACPI HID matching. The shared Intel core consumes the pin arrays and community/GPP descriptors to register pinctrl, GPIO, IRQ, and PM behavior. `MODULE_IMPORT_NS("PINCTRL_INTEL")` declares use of the Intel pinctrl namespace.

## Risks
The file is descriptor-heavy, so risks are incorrect pin numbers, GPIO base mappings, community boundaries, or ACPI ID to SoC-data associations. `INTEL_GPIO_BASE_NOMAP` entries intentionally exclude groups such as SPI/JTAG from normal GPIO numbering; accidental base changes can alter userspace GPIO numbering or irqdomain behavior.

## Test/Build Signals
Build signals are successful compilation with `CONFIG_PINCTRL_ALDERLAKE` and namespace import resolution. Runtime signals include ACPI binding to `alderlake-pinctrl`, successful shared-core probe, correct GPIO community enumeration, and suspend/resume through `intel_pinctrl_pm_ops`.
