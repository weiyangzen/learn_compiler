# Research: sources/linux/drivers/clk/imx/clk-fixup-div.c

## Purpose
Extends the generic i.MX divider with a caller-supplied fixup hook that can rewrite the full register value before it is committed.

## Important APIs/Data Structures
`struct clk_fixup_div` contains a generic divider, delegated ops pointer, and `fixup` callback. The exported constructor is `imx_clk_hw_fixup_divider()`.

## Control Flow
Recalc and determine-rate paths simply delegate to the generic divider ops. The custom set-rate path computes a zero-based divider value from `parent_rate / rate`, updates the field under `imx_ccm_lock`, invokes the fixup callback on the whole register value, and writes the adjusted result.

## Dependencies
Depends on generic divider infrastructure, MMIO, shared `imx_ccm_lock`, and a non-null fixup callback supplied by the caller.

## Integration Points
Lets SoC-specific clock trees model dividers whose encoding or sideband bits cannot be described by the common divider helper alone.

## Risks
The rate-setting math is simplified and does not use the generic divider tables or rounding logic, so it may diverge from hardware expectations for nontrivial encodings. A bad fixup callback can corrupt unrelated bits in the register because it receives the whole word.

## Test/Build Signals
Exported constructor symbol is the build signal. Runtime validation requires a SoC-specific user that exercises both normal divisor updates and the fixup side effects.
