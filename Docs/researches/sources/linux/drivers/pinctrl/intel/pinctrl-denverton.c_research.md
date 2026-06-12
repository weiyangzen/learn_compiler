# Research: sources/linux/drivers/pinctrl/intel/pinctrl-denverton.c

## Purpose

This file is the Intel Denverton SoC pinctrl/GPIO descriptor driver. It does not implement register access itself; it describes Denverton pins, mux groups, functions, pad groups, and communities, then registers a platform driver that hands the data to the shared Intel pinctrl core.

## Important APIs/Data Structures

- `dnv_pins` lists 154 pins covering north Ethernet/NCSI/thermal pins and south DFX, GPP0, and GPP1 pins.
- `dnv_groups` and `dnv_functions` expose native mux choices for `uart0`, `uart1`, `uart2`, and `emmc`.
- `dnv_uart0_modes` and `dnv_uart2_modes` are per-pin mode arrays for groups whose pins do not all use the same hardware mux mode.
- `dnv_north_gpps` and `dnv_south_gpps` describe variable-sized GPIO pad groups through `INTEL_GPP()`.
- `dnv_communities` uses `DNV_COMMUNITY()`, which expands to `INTEL_COMMUNITY_GPPS()` with Denverton register offsets for PAD_OWN, PADCFGLOCK, HOSTSW_OWN, GPI_IS, and GPI_IE.
- `dnv_soc_data` is the exported contract passed to `intel_pinctrl_probe()`.

## Control Flow

The driver matches either ACPI HID `INTC3000` or platform ID `denverton-pinctrl`. Its `.probe` is `intel_pinctrl_probe_by_hid`, which reads the `dnv_soc_data` pointer from match data and invokes the generic Intel core probe. Module initialization uses `subsys_initcall()` instead of `module_platform_driver()`, registering early enough for platform consumers that may depend on GPIOs during subsystem initialization.

## Dependencies

The file depends on Linux platform-driver, module, PM, and pinctrl descriptor headers. Runtime behavior depends on `pinctrl-intel.h` and the implementation in `pinctrl-intel.c`, including GPIO chip setup, IRQ handling, pinmux, pinconf, pad ownership checks, and suspend/resume support.

## Integration Points

ACPI firmware selects the driver with `INTC3000`. Board code or platform-device registration can also bind through `denverton-pinctrl`. Consumers see pinctrl groups/functions and GPIO ranges created by the Intel core from the provided communities and GPP tables. The driver imports namespace `PINCTRL_INTEL`.

## Risks

The highest-risk data is the pin numbering and GPP boundaries: a wrong base, size, or GPIO base would corrupt GPIO-to-pin translation and interrupt status mapping. The per-pin UART mode arrays are also sensitive because they intentionally mix mode values inside one logical group. Community BAR numbers must match firmware resources; north uses BAR 0 and south uses BAR 1. Lock, ownership, and interrupt offsets are hard-coded and must match Denverton silicon documentation.

## Test/Build Signals

Build coverage should include this file with the Intel pinctrl core enabled and verify namespace imports resolve. Runtime smoke signals are successful binding to `INTC3000`, creation of a GPIO chip with the expected ranges, visible pin names under pinctrl debugfs, muxing of UART/eMMC groups, and working GPIO interrupt mask/status handling across both communities.
