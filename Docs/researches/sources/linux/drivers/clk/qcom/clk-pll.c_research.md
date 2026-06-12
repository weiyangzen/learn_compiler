# Research: sources/linux/drivers/clk/qcom/clk-pll.c

## Purpose
- Implements the older non-alpha Qualcomm PLL abstraction with direct `L/M/N` programming, simple post-divider support, vote-based enabling, and SR/SR2 configuration helpers.
- Provides a shared PLL primitive for QCOM drivers that do not use the newer alpha PLL block.

## Important APIs/Data Structures
- `clk_pll_enable()`, `clk_pll_disable()`, `clk_pll_recalc_rate()`, `clk_pll_determine_rate()`, and `clk_pll_set_rate()` form the baseline CCF behavior.
- `wait_for_pll()` polls a status bit used by vote-enabled PLL consumers.
- `clk_pll_configure_sr()` and `clk_pll_configure_sr_hpm_lp()` write static PLL configuration and optionally enable FSM mode with different parameters.
- Exported ops tables are `clk_pll_ops`, `clk_pll_vote_ops`, and `clk_pll_sr2_ops`.

## Control Flow
- Normal enable follows the classic bypass-disable, delay, reset-release, lock-wait, output-enable sequence unless the PLL is already on or in FSM mode.
- Recalc-rate reads the current `L/M/N` values and optional post-divider field from config space to derive output frequency.
- Set-rate finds the nearest supported table entry, optionally disables the running PLL, programs registers, and then re-enables it.
- Vote enable is separate: it only sets the regmap vote bit on a child clock and polls the parent PLL’s status register.
- SR2 enable differs from the baseline path by explicitly using the shared `wait_for_pll()` helper instead of fixed delay-only semantics.

## Dependencies
- Depends on `clk-pll.h` for structure definitions and config payloads.
- Uses shared QCOM helpers from `common.h` for FSM-mode programming constants.
- Relies on regmap and Linux CCF APIs plus kernel delay/math helpers.

## Integration Points
- SoC clock drivers choose between direct PLL ops, vote-only consumer ops, or SR2 ops depending on the hardware topology.
- Configure helpers are typically called during probe before clock registration or before consumers begin changing rates.
- Vote-mode PLLs integrate with branch-style or dedicated vote clocks that act as logical children of the actual PLL.

## Risks
- Table-based rate selection is monotonic but simple; unsupported rates fall back poorly if the frequency table is incomplete.
- The set-rate path tears the PLL down and back up when it is already enabled, so live-consumer safety depends on higher-level sequencing.
- Vote-mode logic assumes the parent clock relationship is modeled correctly in the CCF.

## Test/Build Signals
- The three exported ops tables are the primary build signal for reuse.
- Runtime validation is the absence of vote-enable timeouts, correct recalc-rate behavior, and successful probe-time configuration in dependent drivers.
- No unit tests are present; integration testing occurs through SoC clock controllers that embed `struct clk_pll`.
