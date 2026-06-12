# Research: sources/linux/drivers/pinctrl/intel/pinctrl-sunrisepoint.c

## Purpose
This file describes the Intel Sunrisepoint PCH pinctrl/GPIO hardware variants and binds them to the shared Intel pinctrl core. It covers Sunrisepoint-LP and Sunrisepoint-H by listing their pins, mux groups, mux functions, pad communities, ACPI IDs, and platform driver registration.

## Important APIs/Data Structures
- `sptlp_pins` and `spth_pins`: `struct pinctrl_pin_desc` arrays defining the logical pin numbers and names for LP and H variants.
- `sptlp_groups`, `spth_groups`: `struct intel_pingroup` tables mapping function groups to pins and hardware mux mode values.
- `sptlp_functions`, `spth_functions`: `struct intel_function` tables exposed to pinmux consumers.
- `sptlp_communities`, `spth_communities`: `struct intel_community` arrays describing MMIO community ranges, pad ownership, lock, host software ownership, and interrupt register offsets through `SPT_LP_COMMUNITY` and `SPT_H_COMMUNITY`.
- `sptlp_soc_data`, `spth_soc_data`: `struct intel_pinctrl_soc_data` objects consumed by `intel_pinctrl_probe_by_hid`.

## Control Flow
The file has no local pin operation callbacks. Platform matching selects an SoC data table from `spt_pinctrl_acpi_match`; the platform driver then calls the shared `intel_pinctrl_probe_by_hid` probe helper. The shared core consumes the selected pins, groups, functions, and communities to register pinctrl and GPIO resources. Registration is done from `spt_pinctrl_init()` with `subsys_initcall`, and cleanup unregisters the platform driver from `spt_pinctrl_exit()`.

## Dependencies
This descriptor depends on the Intel pinctrl core declarations in `pinctrl-intel.h`, the pinctrl core `PINCTRL_PIN` descriptors, ACPI platform-device matching, module infrastructure, and PM sleep hooks from `intel_pinctrl_pm_ops`. It imports the `PINCTRL_INTEL` namespace.

## Integration Points
ACPI IDs `INT344B`, `INT3451`, and `INT345D` select the LP or H descriptor. The generated pinctrl device integrates with firmware pin states, GPIO consumers, and suspend/resume handling implemented by the shared Intel driver. The community tables are the critical bridge between logical pins and the register layout used by the common code.

## Risks
The file is almost entirely static hardware description, so wrong pin numbers, group membership, mux mode values, GPIO base mappings, or community bounds would produce silent misrouting at runtime. The `spi1` function group points at `"spi0_grp"` in both LP and H tables, and the `uart2` pin arrays repeat pin `71`; those may be intentional hardware aliases or copy/paste hazards that need hardware-table validation. Since the driver registers at subsystem init time, descriptor mistakes can affect early platform devices.

## Test/Build Signals
Build coverage comes from compiling the Sunrisepoint Intel pinctrl driver with the shared Intel pinctrl core. Runtime signals include successful ACPI match, platform probe through `intel_pinctrl_probe_by_hid`, visible pinctrl/GPIO registration, working mux selection for SPI/UART/I2C/eMMC/SD groups, and suspend/resume without lost GPIO wake or interrupt state.
