# Research: sources/linux/drivers/clk/hisilicon/clk-hi3620.c

## Purpose
This file implements early boot clock registration for the Hi3620 and adds a separate MMC-specific programmable clock block with custom timing control. It mixes simple table-driven registration with bespoke MMC clock ops that tune sampling, drive, and divider fields together.

## Important APIs/Data Structures
- Static tables `hi3620_fixed_rate_clks`, `hi3620_fixed_factor_clks`, `hi3620_mux_clks`, `hi3620_div_clks`, and `hi3620_separated_gate_clks` define the base SoC clock tree.
- `struct hisi_mmc_clock` is the static descriptor for each MMC block, while `struct clk_mmc` carries runtime register addresses and bitfields.
- Important functions are `hi3620_clk_init()`, `hi3620_mmc_clk_init()`, `mmc_clk_determine_rate()`, `mmc_clk_set_timing()`, and `hisi_register_clk_mmc()`.

## Control Flow
- `hi3620_clk_init()` is an early OF declaration path that allocates clock data and registers the base clock tree directly from static tables.
- `hi3620_mmc_clk_init()` separately maps the pctrl node, allocates a onecell provider, registers each MMC clock via `hisi_register_clk_mmc()`, and exports the provider.
- MMC rate handling maps requested rates onto a fixed set of parent/rate pairs, then `mmc_clk_set_timing()` atomically disables the clock, updates sample/drive/divider delay fields, and re-enables it.

## Dependencies
- Depends on Hisilicon common clock helpers, OF early-init APIs, raw MMIO accessors, and common clock framework custom clock ops.
- Uses separate OF compatibles for the base clock controller and the MMC clock block.

## Integration Points
- `CLK_OF_DECLARE` makes both providers available very early in boot, before normal platform-driver probing.
- MMC clocks are exported as a onecell provider and depend on parent clocks like `sd_clk`, `mmc_clk1`, `mmc_clk2`, and `mmc_clk3` defined in the base tree.

## Risks
- `mmc_clk_determine_rate()` mutates the request but returns `-EINVAL`, which is unusual and may rely on caller quirks or legacy expectations.
- MMC timing programming uses hard-coded tuning tuples per rate; adding new rates requires coordinated changes to both selection and delay programming.
- Memory allocated for early OF providers is intentionally never freed, so correctness depends on one-shot boot initialization.

## Test/Build Signals
- Build coverage includes both generic table-driven clock helpers and the custom MMC clock ops.
- Runtime signals include successful early OF provider registration, correct MMC parent/rate selection, and stable card I/O after timing reprogramming at supported rates.
