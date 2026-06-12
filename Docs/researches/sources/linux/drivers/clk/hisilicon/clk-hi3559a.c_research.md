# Research: sources/linux/drivers/clk/hisilicon/clk-hi3559a.c

## Purpose
This file implements the Hi3559AV100 clock driver for two related domains: the main CRG and the SHUB clock block. It combines large fixed-rate inventories, muxes, gates, custom PLL programming, SHUB divider setup, and reset-controller integration behind a shared CRG framework.

## Important APIs/Data Structures
- `struct hi3559av100_pll_clock` and `struct hi3559av100_clk_pll` define the custom PLL descriptor/runtime model used for `apll` and `gpll`.
- Major clock tables include `hi3559av100_fixed_rate_clks_crg`, `hi3559av100_mux_clks_crg`, `hi3559av100_gate_clks`, `hi3559av100_pll_clks`, plus SHUB-specific fixed-rate, mux, divider, and gate tables.
- `struct hisi_crg_funcs` instances `hi3559av100_crg_funcs` and `hi3559av100_shub_crg_funcs` abstract registration/unregistration for the two compatibles.
- Main probe/remove entry points are `hi3559av100_crg_probe()` and `hi3559av100_crg_remove()`.

## Control Flow
- For the main CRG, probe allocates a `hisi_crg_dev`, resolves match data, initializes resets, and calls the chosen `register_clks()` callback.
- The custom PLL path computes fractional, post-divider, feedback, and reference-divider fields, then programs the two PLL control registers directly.
- SHUB registration first forces default divider values through `hi3559av100_shub_default_clk_set()`, then registers fixed-rate, mux, divider, and gate clocks before adding the OF provider.
- Remove tears down resets and delegates clock cleanup through the matched `unregister_clks()` implementation.

## Dependencies
- Depends on Hisilicon common clock helpers, CRG helper abstractions, reset support, platform-driver APIs, and the Hi3559AV100 DT binding header.
- Uses direct `ioremap()` in the SHUB default-clock helper in addition to normal helper-based MMIO usage.

## Integration Points
- Supports two DT compatibles: `"hisilicon,hi3559av100-clock"` and `"hisilicon,hi3559av100-shub-clock"`.
- The driver shares common reset-controller setup across both domains while switching the clock-registration pipeline through match data.
- Provides many leaf clocks for MMC, UART, FMC, DMA, and SHUB serial peripherals.

## Risks
- The custom PLL registration helper does not expose a symmetric unregister path for the raw `clk_register()` PLLs, so lifetime assumptions depend on device longevity.
- SHUB default programming writes fixed register values before full clock registration; that is convenient but makes the driver stateful even before provider export.
- A malformed fixed-rate table entry can silently propagate bad rates into mux and divider trees; one example worth scrutiny is any unusually large literal in the fixed-rate list.

## Test/Build Signals
- Build-time coverage is good because the file exercises fixed-rate, mux, divider, gate, custom PLL, reset, and dual-compatible probe flows.
- Runtime signals include successful provider creation for both compatibles, correct PLL programming behavior, and expected SHUB default frequencies for SSP/UART paths.
