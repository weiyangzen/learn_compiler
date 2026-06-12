# Research: sources/linux/drivers/clk/samsung/clk-s5pv210.c

## Purpose
This file defines the main clock tree for Samsung S5PV210 and closely related S5P6442 SoCs. It is a large descriptor-driven driver that encodes muxes, dividers, gates, fixed clocks, fixed factors, PLLs, and DT init hooks for both variants.

## Important APIs/Data Structures
- Extensive parent-name arrays like `mout_apll_p`, `mout_group2_p`, and variant-specific lists drive mux registration.
- Static descriptor tables such as `mux_clks`, `div_clks`, `gate_clks`, `s5pv210_*`, and `s5p6442_*` describe the topology.
- `s5pv210_pll_clks` and `s5p6442_pll_clks` select PLL types and offsets consumed by `samsung_clk_register_pll()`.
- `s5pv210_clk_regs` captures register state for suspend/resume save/restore.

## Control Flow
The internal worker `__s5pv210_clk_init()` allocates a Samsung provider, registers early muxes first, then branches on `is_s5p6442` to install the correct variant-specific fixed clocks, PLLs, muxes, dividers, and gates. It then appends the common mux/divider/gate layers, fixed-factor clocks, and a small alias set.

Finally it enables sleep-state preservation via `samsung_clk_sleep_init()`, publishes the provider with `samsung_clk_of_add_provider()`, and logs key PLL-derived rates. DT entry is via `s5pv210_clk_dt_init()` and `s5p6442_clk_dt_init()`, each hooked through `CLK_OF_DECLARE()` after mapping the CMU block with `of_iomap()`.

## Dependencies
- Samsung common helpers from `clk.h` and `clk-pll.h`.
- DT register mapping and early clock-provider registration infrastructure.
- Clock IDs from `dt-bindings/clock/s5pv210.h`.

## Integration Points
- Supplies the parent clocks later consumed by subsystems such as the separate AUDSS driver.
- Uses the shared Samsung registration and suspend/resume infrastructure in `clk.c`.
- Exposes both DT-facing clock IDs and a small set of legacy aliases for older board support.

## Risks
- The file is dominated by large static tables, so subtle register or parent-index mistakes are easy to introduce and hard to detect by inspection.
- The S5PV210 and S5P6442 paths share one implementation but differ in clock formulas and topology, increasing regression risk when editing shared sections.
- Output rate logging uses post-registration clock lookups, so broken intermediate parents can surface only indirectly.

## Test/Build Signals
- Boot-time `pr_info()` output shows `mout_apll`, `mout_mpll`, `mout_epll`, and `mout_vpll` rates, providing a basic smoke signal.
- Registration failures are surfaced by shared Samsung helper logging.
- Suspend/resume correctness depends on the listed register-save table and downstream device behavior rather than explicit unit tests.
