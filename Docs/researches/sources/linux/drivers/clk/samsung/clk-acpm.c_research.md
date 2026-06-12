# Research: sources/linux/drivers/clk/samsung/clk-acpm.c

## Purpose
This file implements a Samsung Exynos clock provider whose rates are controlled indirectly through ACPM firmware instead of direct register programming. It exposes ACPM-managed DVFS domains as Linux clocks.

## Important APIs/data structures
- `struct acpm_clk`: per-clock runtime object containing Linux `clk_hw`, ACPM handle, mailbox channel ID, and firmware clock ID.
- `struct acpm_clk_variant`: currently just stores the exported clock name.
- `struct acpm_clk_driver_data`: groups the variant table, clock count, and mailbox channel selection.
- `gs101_acpm_clks[]` and `acpm_clk_gs101`: static description of the supported GS101 ACPM clocks.
- `acpm_clk_recalc_rate()`, `acpm_clk_determine_rate()`, `acpm_clk_set_rate()`: `clk_ops` methods backed by ACPM DVFS operations.
- `acpm_clk_probe()`: provider-registration path.

## Control flow
- Probe obtains the ACPM handle from the parent device node using `devm_acpm_get_by_node()`.
- It picks the GS101 driver data, allocates a `clk_hw_onecell_data` container and an array of `struct acpm_clk`.
- The probe loop assigns sequential ACPM clock IDs, attaches the common handle and mailbox channel, registers each `clk_hw`, and stores it in the onecell provider array.
- `acpm_clk_recalc_rate()` queries firmware with `handle->ops.dvfs_ops.get_rate()`.
- `acpm_clk_set_rate()` asks firmware to change the rate with `set_rate()`.
- `acpm_clk_determine_rate()` intentionally does not refine the request because the driver cannot predict the exact resulting rate before firmware applies it.
- Successful probe finishes by installing an OF clock provider with `devm_of_clk_add_hw_provider()`.

## Dependencies
- Linux common clock framework and platform driver infrastructure.
- Samsung ACPM protocol support from `<linux/firmware/samsung/exynos-acpm-protocol.h>`.
- Device-managed allocation and OF clock-provider helpers.

## Integration points
- Built only when `CONFIG_EXYNOS_ACPM_CLK` is enabled through Samsung Kconfig/Makefile wiring.
- Requires a parent device that already exposes an ACPM protocol endpoint.
- Exports a onecell clock provider for platform devices matching `"gs101-acpm-clk"` in the platform ID table.

## Risks
- The implementation hardcodes GS101 data and uses `acpm_clk_gs101` directly in probe, so variant extensibility is not yet generalized.
- It assumes ACPM clock IDs are zero-based, contiguous, and gapless; the source comment makes that coupling explicit.
- `determine_rate()` returns success without adjusting the request, so consumers only learn the actual rate after the firmware change and subsequent `recalc_rate()`.
- Failure in ACPM firmware interactions surfaces as clock API errors, which can look like generic rate-setting failures to consumers.

## Test/build signals
- Build signals include successful compilation against the ACPM protocol header and Kconfig gating through `EXYNOS_ACPM_CLK`.
- Runtime signals are successful ACPM handle acquisition, clock registration, and correct rate get/set behavior through firmware.
- Probe failure paths already emit `dev_err_probe()` diagnostics for handle acquisition and clock registration issues.
