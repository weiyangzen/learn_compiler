# Research: sources/linux/drivers/clk/imx/clk-fixup-mux.c

## Purpose
Adds a fixup callback around the generic i.MX mux so callers can rewrite the register value before committing a parent change.

## Important APIs/Data Structures
`struct clk_fixup_mux` embeds `struct clk_mux`, delegated ops, and a `fixup` callback. `imx_clk_hw_fixup_mux()` is the exported constructor.

## Control Flow
`get_parent` delegates to the generic mux ops. `set_parent` locks `imx_ccm_lock`, clears and rewrites the mux field with the requested index, calls the fixup callback on the whole register image, and writes the final value.

## Dependencies
Depends on common mux infrastructure, MMIO, shared `imx_ccm_lock`, and caller-supplied parent arrays and fixup logic.

## Integration Points
Used when a mux selection requires setting companion bits or preserving hardware-specific encodings that the plain mux helper cannot represent.

## Risks
Unlike the generic mux helper, the code writes the raw index rather than a table-translated value, so callers must ensure index-to-value identity if they use it. As with the fixup divider, a buggy callback can modify unrelated bits in the register.

## Test/Build Signals
Build signal is the exported constructor symbol. Runtime confidence comes from correct parent switching on SoC-specific users with nonstandard register semantics.
