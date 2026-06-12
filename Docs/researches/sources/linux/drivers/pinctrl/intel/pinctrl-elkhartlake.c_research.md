# Research: sources/linux/drivers/pinctrl/intel/pinctrl-elkhartlake.c

## Purpose

This file describes Intel Elkhart Lake PCH GPIO/pinctrl hardware for the shared Intel pinctrl core. Elkhart Lake is represented as multiple ACPI-addressable communities, each with its own `intel_pinctrl_soc_data`, selected by ACPI `_UID`.

## Important APIs/Data Structures

- `EHL_*` register offset macros define PAD_OWN, PADCFGLOCK, HOSTSW_OWN, GPI_IS, and GPI_IE offsets used by every community.
- `EHL_COMMUNITY()` wraps `INTEL_COMMUNITY_GPPS()` for variable-size pad groups.
- `ehl_community0_pins` through `ehl_community5_pins` define pin names for six separate controllers: community 0 includes GPP_B/T/G; community 1 includes GPP_V/H/D/U and vGPIO; community 2 is DSW; community 3 includes CPU, GPP_S/A, and vGPIO_3; community 4 includes GPP_C/F, HVCMOS, and GPP_E; community 5 is GPP_R.
- Each `ehl_community*_gpps` table maps pin ranges to hardware GPP register numbers and GPIO bases.
- Each `ehl_community*_soc_data` sets a `.uid` string from `"0"` through `"5"`.
- `ehl_soc_data_array` is the ACPI match payload consumed by `intel_pinctrl_probe_by_uid()`.

## Control Flow

The platform driver binds to ACPI HID `INTC1020`. Probe calls `intel_pinctrl_probe_by_uid`, which scans `ehl_soc_data_array` for a `uid` matching the ACPI companion device and then calls the common Intel probe. The file uses `module_platform_driver()`, so registration follows standard module init/exit flow.

## Dependencies

The driver depends on the `PINCTRL_INTEL` namespace for probing, PM operations, GPIO registration, IRQ handling, and pin configuration. It uses standard Linux ACPI device matching and platform-driver infrastructure. There are no local register operations beyond descriptor macros.

## Integration Points

Firmware must expose `INTC1020` devices with `_UID` values matching the `uid` fields. The shared core turns each selected `soc_data` into a pinctrl device, GPIO chip, pin ranges, and IRQ domain. Unlike some older SoC files, this file does not provide mux groups/functions; it primarily exposes GPIO/pinctrl pin descriptors and pad grouping.

## Risks

The UID-to-community mapping is the central risk: if firmware `_UID` values differ, `intel_pinctrl_get_soc_data()` will return no matching data. GPIO bases are not always equal to pin bases, so incorrect values in `INTEL_GPP()` would break GPIO offsets, pin ranges, and interrupt delivery. The vGPIO and DSW ranges may have platform-specific ownership expectations, making ACPI HOSTSW_OWN and PAD_OWN behavior important. Because groups/functions are absent, consumers expecting named mux functions from this driver will not find them.

## Test/Build Signals

Build validation should ensure this driver and `pinctrl-intel.c` compile with ACPI and PM support. Runtime checks should confirm all `INTC1020` `_UID` instances bind, pin counts match each `*_pins` table, GPIO chips expose expected bases/ranges, suspend/resume uses `intel_pinctrl_pm_ops`, and interrupts clear/mask through the EHL GPI_IS/GPI_IE offsets.
