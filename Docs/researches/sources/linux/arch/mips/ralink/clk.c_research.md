# Research: sources/linux/arch/mips/ralink/clk.c

## Purpose
This file initializes timer-related clocking for non-GIC Ralink/MediaTek MIPS SoCs. It chooses the correct DT clock provider node and clock index for the detected SoC, resolves the CPU clock, and programs the MIPS high-precision timer frequency.

## Important APIs/data structures
- `clk_cpu(int *idx)`: maps `ralink_soc` values to a DT compatible string and provider clock index.
- `plat_time_init()`: timer/clock initialization entry point.

## Control flow
`plat_time_init()` first calls `ralink_of_remap()` to prepare access to SoC registers, asks `clk_cpu()` for the clock-provider compatible string and clock index, initializes OF clocks, resolves the provider node, obtains the CPU clock via `of_clk_get_from_provider()`, logs its rate in MHz, sets `mips_hpt_frequency` to half that rate, releases the clock, and calls `timer_probe()`. If the SoC cannot be mapped to a known clock index or the provider clock lookup fails, the function panics.

## Dependencies
- Global SoC classification in `ralink_soc`.
- OF clock framework, Ralink register remapping helper, and generic MIPS timer probe.

## Integration points
- Used on Ralink SoCs that do not build the GIC timer path.
- Depends on SoC identification having happened before time initialization and on DT exposing the expected clock provider nodes.

## Risks
- Unknown `ralink_soc` values or missing provider clocks cause immediate panic.
- The compatible string and index table is hand-maintained and must track DT bindings precisely.

## Test/build signals
- Boot log `CPU Clock: ...MHz` confirms successful clock-provider lookup and timer setup.
- Timekeeping correctness validates the chosen provider index for each SoC variant.
