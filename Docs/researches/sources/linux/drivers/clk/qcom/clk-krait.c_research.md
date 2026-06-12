# Research: sources/linux/drivers/clk/qcom/clk-krait.c

## Purpose
- Implements Krait-specific CPU/L2 mux and divide-by-two clock primitives that are programmed through indirect L2 register access rather than regmap.
- Supports parent switching with platform errata handling and a lightweight divider abstraction needed by Krait CPU clock trees.

## Important APIs/Data Structures
- `__krait_mux_set_sel()` performs the actual parent switch while holding a shared spinlock and optionally disabling secondary-source clock gating for affected SoCs.
- `krait_mux_set_parent()` and `krait_mux_get_parent()` adapt the indirect register encoding to/from CCF parent indices.
- `krait_div2_determine_rate()`, `krait_div2_set_rate()`, and `krait_div2_recalc_rate()` expose the limited divider hardware through the CCF.
- Exported ops are `krait_mux_clk_ops` and `krait_div2_clk_ops`.

## Control Flow
- Mux set-parent translates the requested CCF parent index to a hardware select value, caches it, and only touches hardware if the CPU clock is currently enabled.
- The raw mux helper may mirror settings into a low-power shadow field and adds a barrier plus microsecond delay to guarantee the switch completes.
- Divider set-rate clears the divisor field, effectively programming the divide-by-two case that this driver actually uses.
- Divider recalc-rate reads the raw divisor field, converts it to one of the hardware-supported even divisors, and computes the effective rate from the parent.

## Dependencies
- Uses Krait L2 indirect register accessors from `<asm/krait-l2-accessors.h>`.
- Depends on Linux CCF helpers like `clk_mux_index_to_val()` and `__clk_mux_determine_rate_closest`.
- Uses kernel spinlocks, delays, and basic register access primitives.

## Integration Points
- SoC-specific Krait CPU clock drivers populate `krait_mux_clk` and `krait_div2_clk` descriptors and attach the exported ops.
- The file’s shared spinlock serializes primary and secondary mux programming because both touch the same cp15-backed register.
- The erratum hook for `disable_sec_src_gating` is an explicit integration point for APQ/IPQ8064-style quirks.

## Risks
- Hardware access is indirect and CPU-local; wrong offsets or masks can perturb critical CPU clock state.
- The code assumes the divider only needs the divide-by-two configuration even though hardware supports more divisors.
- Skipping hardware writes when the clock is logically disabled keeps software state and hardware state loosely coupled until re-enable.

## Test/Build Signals
- Exported ops indicate reuse by external Krait clock controller code.
- Runtime validation is mainly safe CPU parent switching without hangs and correct divide-by-two rate reporting.
- No direct tests exist; failures here are likely to show up as bring-up instability on Krait systems.
