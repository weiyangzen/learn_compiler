# Research: sources/linux/drivers/clk/hisilicon/clk-hi3670.c

## Purpose
Defines the Hi3670 clock tree for multiple register blocks: CRGCTRL, PMU, PCTRL, SCTRL, IOMCU, and two media domains. The file is a data-heavy SoC description that turns dt-bindings clock IDs into fixed-rate, fixed-factor, gate, mux, and divider registrations.

## Important APIs/Data Structures
Uses `struct hisi_fixed_rate_clock`, `hisi_fixed_factor_clock`, `hisi_gate_clock`, `hisi_mux_clock`, and `hisi_divider_clock` arrays to describe the hardware. The probe path dispatches by compatible string through `hi3670_clk_match_table` and calls per-domain init helpers such as `hi3670_clk_crgctrl_init()` and `hi3670_clk_media1_init()`.

## Control Flow
`hi3670_clk_probe()` matches the platform device against a domain-specific compatible, then invokes the matching init function. Each init function allocates `struct hisi_clock_data` with `hisi_clk_alloc()`, registers the relevant clock arrays in a fixed order, and finally exposes the onecell provider with `of_clk_add_provider()`.

## Dependencies
Depends on the shared HiSilicon helpers from `clk.h`/`clk.c`, Linux common clock provider APIs, platform device probing, and `dt-bindings/clock/hi3670-clock.h` for stable clock IDs.

## Integration Points
Consumes multiple DT compatibles from `hi3670_clk_match_table`, so board DTS files can model each register island separately. Other drivers consume the resulting clock names and IDs through the common clock framework provider published per domain.

## Risks
The file is mostly declarative, so the main failure modes are wrong offsets, parent lists, or IDs. Because each domain has separate init functions and tables, mismatched provider sizes or missing registrations can silently break downstream consumers in one domain while leaving others functional.

## Test/Build Signals
Built as a platform driver with `hi3670_clk_driver` and registered at init via `hi3670_clk_init()`. Useful signals are successful provider registration per domain and absence of `failed to register clock` errors from the shared helper layer during boot.
