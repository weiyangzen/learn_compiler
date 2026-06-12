# Research: sources/linux/drivers/pinctrl/intel/pinctrl-broxton.c

## Purpose
This file supplies Broxton and Apollo Lake pin, group, function, community, ACPI, and platform-ID data to the shared Intel pinctrl core. It supports multiple controller instances selected by ACPI UID.

## Important APIs/Data Structures
Register offset macros define the Broxton-style community layout: `BXT_PAD_OWN`, `BXT_PADCFGLOCK`, `BXT_HOSTSW_OWN`, `BXT_GPI_IS`, and `BXT_GPI_IE`. `BXT_COMMUNITY()` wraps `INTEL_COMMUNITY_SIZE()`. The file defines separate `intel_pinctrl_soc_data` blocks for Broxton north, northwest, west, southwest, and south communities, plus Apollo Lake north, northwest, west, and southwest communities. Group/function arrays describe muxable interfaces such as PWM, UART, SSP, I2C, eMMC, SDIO, and SD card pins.

## Control Flow
The driver is registered with `subsys_initcall`. ACPI IDs `INT3452` and `INT34D1`, or platform IDs `apollolake-pinctrl` and `broxton-pinctrl`, select arrays of SoC data. Probe is entirely delegated to `intel_pinctrl_probe_by_uid`, which chooses the matching `intel_pinctrl_soc_data` by ACPI UID and registers pinctrl/GPIO/IRQ support.

## Dependencies
The file depends on `pinctrl-intel.h`, platform and ACPI/module infrastructure, and shared Intel PM operations. It imports the `PINCTRL_INTEL` namespace.

## Integration Points
The key integration point is UID-based multi-instance probing. Each SoC data block has a `.uid` string matching firmware enumeration. Shared Intel core code consumes pins, groups, functions, and communities and handles runtime pinctrl operations.

## Risks
UID mismatches can bind a controller instance to the wrong pin table. Because many groups use alternate mode numbers or per-pin mode arrays, wrong mode data can break peripheral muxing while still compiling cleanly. GPIO numbering derives from community definitions and can change if padgroup boundaries are edited incorrectly.

## Test/Build Signals
Build signal is successful compilation under `CONFIG_PINCTRL_BROXTON`. Runtime signals include correct ACPI/platform match, one probe per expected UID, successful shared-core registration, and working mux selection for listed peripheral groups.
