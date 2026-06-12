# Research: sources/linux/drivers/bus/tegra-gmi.c

## Purpose

This file implements the NVIDIA Tegra Generic Memory Interface (GMI) bus driver for SNOR-style child devices. It parses one child node’s bus timing and chip-select parameters from DT, programs the GMI timing/configuration registers, enables the controller through runtime PM and reset sequencing, and then populates child devices.

## Important APIs/Data Structures

- `struct tegra_gmi` stores the mapped register base, clock and reset handles, and the assembled `snor_config`, `snor_timing0`, and `snor_timing1` register images.
- `tegra_gmi_parse_dt()` is the main policy decoder for child-node booleans, widths, and chip-select selection.
- `tegra_gmi_enable()` and `tegra_gmi_disable()` implement the controller bring-up and shutdown sequence around runtime PM and reset control.
- Runtime PM hooks `tegra_gmi_runtime_resume()` and `tegra_gmi_runtime_suspend()` own the parent `gmi` clock.

## Control Flow

- Probe allocates state, maps the register bank, acquires the `gmi` clock and reset, initializes the common Tegra OPP table, parses DT policy from the first available child, and enables the controller.
- `tegra_gmi_parse_dt()` requires at least one child node, warns if there are more than one because only a single child/chip-select is supported, decodes a chip-select from `ranges` or `reg`, validates it is below eight, and assembles the config/timing register values from `nvidia,snor-*` properties or documented defaults.
- `tegra_gmi_enable()` enables runtime PM, resumes the device, asserts then deasserts reset with a delay, writes the timing registers, sets `TEGRA_GMI_CONFIG_GO`, and starts controller operation.
- Probe then populates child devices with `of_platform_default_populate()`. Remove depopulates children and disables the controller.
- Runtime PM resume enables the GMI clock; runtime suspend disables it.

## Dependencies

- Tegra clock, reset, runtime PM, and OPP-table helpers.
- DT property parsing for SNOR timing and polarity/bus-width options.
- OF child population.

## Integration Points

- The child SNOR/peripheral node provides nearly all hardware policy, including bus width, mux mode, timing widths, and chip-select routing.
- Downstream child device probing is delayed until the controller registers are fully programmed and `GO` is set.
- Runtime PM controls the parent interface clock, while the explicit enable/disable helpers manage the controller’s reset state and operating bit.

## Risks

- Only one child is meaningfully supported because the driver lacks chip-select address decoding for multiple devices; extra children are warned about but not fully supported.
- Probe enables runtime PM inside `tegra_gmi_enable()` and relies on the custom disable path to balance it; sequencing mistakes here can leave PM state inconsistent.
- If child DT omits both `ranges` and `reg`, chip-select decoding fails outright.
- Timing properties are accepted largely as raw field values with default fallbacks, so no higher-level validation protects against electrically invalid combinations.

## Test/Build Signals

- Build signal: module registration via `module_platform_driver(tegra_gmi_driver)` and PM-ops wiring.
- Runtime signal: successful probe should program timing registers, set the `GO` bit, and populate child devices.
- Policy signal: invalid or unsupported chip-select values should fail probe before controller enablement.
- Removal signal: `of_platform_depopulate()` plus `tegra_gmi_disable()` should leave the controller halted and reset asserted.
