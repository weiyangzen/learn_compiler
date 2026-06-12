# Research: sources/linux/drivers/mmc/host/meson-mx-sdhc-clkc.c

## Purpose
This file provides the clock-controller helper for the older Amlogic Meson MX SDHC host. It registers a source mux, divider, and four gated child clocks backed by the SDHC `CLKC` register so the MMC driver can manage module, TX, RX, and SD clocks through the common clock framework.

## Important APIs/Data Structures
- `struct meson_mx_sdhc_clkc` embeds `clk_mux`, `clk_divider`, and four `clk_gate` objects.
- `meson_mx_sdhc_src_sel_parents` describes four firmware-provided input clocks named `clkin0` through `clkin3`.
- `meson_mx_sdhc_div_table` maps the hardware divider field to supported divisors, including sparse low-speed values.
- `meson_mx_sdhc_register_clkc()` is the exported helper used by the SDHC MMC driver to register all clock hardware and populate `clk_bulk_data`.

## Control Flow
The registration helper allocates clock-controller state, wires the source mux to `MESON_SDHC_CLKC[17:16]`, registers the divider on `MESON_SDHC_CLKC[11:0]`, then registers four gates using bits 15, 14, 13, and 12. Each gate is returned through the caller-provided bulk clock array so the host driver can prepare/enable or disable them together.

## Dependencies
- Linux common clock framework, device-managed allocation/registration, platform device types, and the shared `meson-mx-sdhc.h` register definitions.
- The caller must pass the already mapped SDHC base address and an array large enough for the four bulk clocks.
- Parent clocks are resolved by firmware names, so device tree clock naming must match the expected `clkin*` entries.

## Integration Points
- Directly used by `meson-mx-sdhc-mmc.c` during probe after the SDHC MMIO region is mapped.
- Populates `host->bulk_clks`, from which the MMC driver selects `bulk_clks[1].clk` as `sd_clk`.
- Shares all register offsets and bit positions with `meson-mx-sdhc.h`.

## Risks
- Clock gate bulk indices are positional and must remain aligned with the MMC driver's expectations.
- The divider table is sparse and hardware-specific; unsupported rate requests will round through the clock framework rather than produce arbitrary dividers.
- Clock names are generated from `dev_name(dev)`, so duplicate device naming or parent-clock firmware mismatches can break registration.

## Test/Build Signals
- Build coverage requires `CONFIG_COMMON_CLK` style clock-provider APIs and the Meson MX SDHC driver.
- Probe failures in the consumer driver will surface when any mux/divider/gate registration or `devm_clk_hw_get_clk()` lookup fails.
- Runtime validation comes indirectly from successful MMC clock-rate changes and `clk_bulk_prepare_enable()` in the SDHC host driver.
