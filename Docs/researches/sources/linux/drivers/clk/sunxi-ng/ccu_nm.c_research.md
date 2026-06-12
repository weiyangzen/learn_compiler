# Research: sources/linux/drivers/clk/sunxi-ng/ccu_nm.c

## Purpose
This file implements `clk_ops` for SUNXI CCU N/M clocks and PLLs, including optional fractional mode, sigma-delta modulation, lock waiting, and fixed post-dividers.

## Important APIs/Data Structures
- Private `_ccu_nm` holds the active N/M search range and selected values.
- `ccu_nm_calc_rate()` computes `parent * N / M`.
- `ccu_nm_find_best()` searches valid N/M combinations using `ccu_is_better_rate()`.
- `ccu_nm_recalc_rate()` can return a fractional-mode or sigma-delta-derived rate instead of plain integer math.
- `ccu_nm_ops` is the exported operations table.

## Control Flow
- Determine-rate first applies fixed post-divider scaling, then enforces local min/max limits.
- If the requested rate matches a supported fractional or sigma-delta entry, the helper returns that rate directly.
- Otherwise it enumerates integer N/M combinations.
- Set-rate prefers fractional mode when available, otherwise sigma-delta mode when available, and otherwise programs plain N/M factors.
- After register writes it waits for the hardware lock bit.

## Dependencies
- Linux clock-provider and MMIO helpers.
- Local fractional, gate, NM, and sigma-delta helper headers.

## Integration Points
- This is the main implementation behind many audio/video/peripheral PLLs declared in SoC-specific CCU files.
- Integrates with `ccu_frac.c` and `ccu_sdm.c` for specialized output-rate handling.

## Risks
- There are two layers of rate limits: `common.min_rate/max_rate` and `nm.min_rate/max_rate`, and only the latter are used by this file’s local determine-rate logic.
- Fractional mode assumes some SoCs require `M = 0` before enabling the fractional path.
- Sigma-delta support is table-driven and not generically derivable.

## Test/Build Signals
- Build signal is exported `ccu_nm_ops`.
- Runtime signals are correct integer/fractional/SDM PLL behavior and successful lock acquisition after rate changes.
