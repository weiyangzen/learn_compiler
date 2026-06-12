# Research: sources/linux/drivers/clk/actions/owl-factor.c

## Purpose
Implements programmable factor clocks whose output rate is defined by a table of encoded multiplier/divider tuples rather than a simple linear divider.

## Important APIs/Data Structures
- Table search helpers: `_get_table_maxval()`, `_get_table_div_mul()`, `_get_table_val()`, `owl_clk_val_best()`.
- Public helpers: `owl_factor_helper_round_rate()`, `owl_factor_helper_recalc_rate()`, `owl_factor_helper_set_rate()`.
- CCF hooks: `owl_factor_determine_rate()`, `owl_factor_recalc_rate()`, `owl_factor_set_rate()`, `owl_factor_ops`.

## Control Flow
Determine-rate uses `owl_factor_helper_round_rate()`, which picks the best encoded table value for the target rate. If `CLK_SET_RATE_PARENT` is set, `owl_clk_val_best()` iterates all table entries, rounds the parent rate via `clk_hw_round_rate()`, and chooses the best attainable rate not exceeding the request. Recalc reads the encoded field from regmap, resolves it through the factor table, warns on zero divisors unless allowed, and computes `parent_rate * mul / div`. Set-rate selects the encoded table value closest to the desired rate, masks it into the register field, and writes it out.

## Dependencies
- Regmap for register access.
- Common clock framework parent-rate negotiation and flag handling.
- `do_div`, `DIV_ROUND_UP`, and table metadata from `owl-factor.h`.

## Integration Points
- Used by standalone factor clocks and by composite clocks in `owl-composite.c`.
- SoC files use it for SD, display, noc, bisp, hde, vce, vde, and related clocks whose divisors are non-linear.

## Risks
- `_get_table_val()` and `owl_clk_val_best()` choose the first acceptable rate not exceeding the request, favoring conservative frequencies; that may differ from a nearest-rate policy expected by consumers.
- Regmap return codes are ignored throughout.
- If the table lacks a matching encoded value, recalc can leave `mul=0/div=0`, causing fallback behavior or warnings rather than a hard failure.

## Test/Build Signals
- Build signal is correct linkage with table-using SoC files and composites.
- Runtime signals are accurate `determine_rate` behavior and stable encoded-field programming for clocks like SD and display pipelines.
