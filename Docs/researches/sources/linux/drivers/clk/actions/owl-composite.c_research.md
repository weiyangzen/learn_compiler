# Research: sources/linux/drivers/clk/actions/owl-composite.c

## Purpose
Implements composite clock operations for Owl SoCs by combining mux, gate, and one of several rate-control strategies: divider, programmable factor, fixed factor, or pure pass-through.

## Important APIs/Data Structures
- Parent selection helpers: `owl_comp_get_parent()`, `owl_comp_set_parent()`.
- Gate helpers: `owl_comp_disable()`, `owl_comp_enable()`, `owl_comp_is_enabled()`.
- Rate paths:
  - Divider: `owl_comp_div_determine_rate()`, `owl_comp_div_recalc_rate()`, `owl_comp_div_set_rate()`
  - Factor: `owl_comp_fact_determine_rate()`, `owl_comp_fact_recalc_rate()`, `owl_comp_fact_set_rate()`
  - Fixed factor: `owl_comp_fix_fact_*`
- Exported `struct clk_ops`: `owl_comp_div_ops`, `owl_comp_fact_ops`, `owl_comp_fix_fact_ops`, `owl_comp_pass_ops`.

## Control Flow
Each `clk_ops` variant dispatches through the embedded `struct owl_composite`. Parent switching always uses `owl_mux_helper_*`, gating always uses `owl_gate_*`, and the rate path is selected by the composite type. Divider composites delegate to generic CCF divider helpers; factor composites use Owl table-driven helpers; fixed-factor composites reuse `clk_fixed_factor_ops` for recalc/determine and intentionally treat `set_rate` as a no-op because the rounded rate already guarantees no hardware change is needed.

## Dependencies
- Shared Owl headers for mux, gate, divider, factor, and fixed-factor components.
- CCF helpers: `divider_determine_rate()`, `clk_hw_determine_rate_no_reparent()`, fixed-factor ops.
- Regmap is consumed indirectly through the underlying component helpers.

## Integration Points
- Used heavily by the SoC files through macros in `owl-composite.h` to describe clocks like SD, UART, PWM, NAND, display, and bus clocks.
- Serves as the main composition layer above the lower-level gate/mux/divider/factor primitives.
- Integrates with the generic clock framework by exporting complete `clk_ops` sets for registration.

## Risks
- `owl_comp_fix_fact_set_rate()` always returns success; that relies on determine-rate behavior to prevent impossible requests from propagating.
- Composite instances assume all embedded component fields are initialized consistently by macros; missing mux or gate setup would surface as broken runtime operations rather than compile errors.
- There is no locking in this layer; correctness depends on regmap/MMIO semantics and caller serialization expectations in CCF.

## Test/Build Signals
- Compile-time signal is successful linkage against all underlying helper symbols.
- Runtime signals include parent switching, gate state, and rate changes on composite clocks created in `owl-s500.c`, `owl-s700.c`, and `owl-s900.c`.
- Failures typically manifest as bad calculated rates or missing clock enable transitions rather than explicit diagnostics.
