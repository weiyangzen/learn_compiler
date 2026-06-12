# Research: sources/linux/drivers/clk/qcom/clk-hfpll.c

## Purpose
- Implements an older Qualcomm HFPLL clock primitive with integer-only rate programming, optional VCO selection, one-time hardware initialization, and spinlock-protected enable/set-rate sequences.
- Serves platforms that use the dedicated HFPLL programming model instead of the newer alpha PLL framework.

## Important APIs/Data Structures
- `__clk_hfpll_init_once()` writes fixed configuration, integer `M/N`, optional user/VCO selection, and droop settings exactly once.
- `__clk_hfpll_enable()` and `__clk_hfpll_disable()` implement the raw mode-bit transitions for bypass, reset, lock wait, and output control.
- `clk_hfpll_determine_rate()` clamps the requested rate to the allowed range and rounds it to an integer multiple of the parent rate.
- `struct clk_hfpll` and `struct hfpll_data` are declared in `clk-hfpll.h` and provide per-instance register layout and policy.
- Exported `clk_ops_hfpll` includes `.init`, `.enable`, `.disable`, `.is_enabled`, `.determine_rate`, `.set_rate`, and `.recalc_rate`.

## Control Flow
- The `.init` callback checks boot state; if the PLL is already fully on, it verifies the lock bit and otherwise falls back to normal one-time initialization.
- Enable takes a spinlock, checks whether the three core mode bits are already set, and if not runs the raw bring-up sequence.
- Set-rate optionally disables a running PLL, updates VCO selection and integer `L` value, then re-enables it if needed.
- Recalc-rate simply multiplies the programmed `L` value by the parent rate because the implementation is integer-only.

## Dependencies
- Uses regmap for register I/O and Linux CCF for `clk_hw` integration.
- Depends on `clk-regmap.h` for the embedded regmap-backed clock base.
- Uses kernel delay, error, and spinlock primitives.

## Integration Points
- SoC drivers provide a populated `hfpll_data` block and register `struct clk_hfpll` as a normal CCF clock.
- The implementation expects no active downstream users during rate programming, which shapes how controller drivers should expose or sequence HFPLL-backed clocks.
- Optional `user_reg` VCO bits let the same code support HFPLL instances with low/high VCO bands.

## Risks
- The set-rate path explicitly assumes no active downstream consumers; violating that assumption can glitch live clocks.
- Initialization is partially stateful through `init_done`, so mixed firmware/kernel ownership has to preserve the underlying assumptions about what has already been programmed.
- Lock polling uses either a status bit or fixed delay fallback; missing status hardware reduces observability.

## Test/Build Signals
- Exported symbol `clk_ops_hfpll` indicates this file is meant for reuse by multiple QCOM drivers.
- Runtime validation is mostly clock stability, correct integer rounding, and no warnings from the init path when the PLL is found on but unlocked.
- No standalone tests exist; build success depends on matching `clk-hfpll.h` struct layout and use by dependent drivers.
