# Research: sources/linux/drivers/clk/imx/clk-divider-gate.c

## Purpose
Implements an i.MX clock primitive where a divider value doubles as the gate state: zero disables the clock, nonzero values encode the divisor, and disabled clocks cache their previous divider for restoration.

## Important APIs/Data Structures
`struct clk_divider_gate` embeds a generic divider and stores `cached_val`. Exported constructor `imx_clk_hw_divider_gate()` chooses between read-only and full ops based on `CLK_DIVIDER_READ_ONLY`.

## Control Flow
Enabled-state recalc reads the register directly, while the writable path caches the last nonzero divisor when disabled and uses that cached value for rate queries and later re-enable. `set_rate` either updates the live register or just stores the encoded divisor if the clock is currently disabled.

## Dependencies
Depends on generic divider helpers, MMIO, caller-supplied lock, and the shared i.MX `clk.h` contract.

## Integration Points
Useful for CCM blocks where writing zero fully gates the clock. SoC-specific clock trees can use the constructor instead of modeling a separate gate plus divider.

## Risks
If no preset divider has been cached, `enable` fails with `-EINVAL`, so callers must ensure a valid rate is set first or that firmware left a nonzero divisor. Disabling writes zero to the whole register, which assumes no unrelated bits share that word.

## Test/Build Signals
Build signal is constructor visibility to SoC drivers. Runtime signals include correct restoration of divider values after disable/enable cycles and no `no valid preset rate` errors in normal initialization.
