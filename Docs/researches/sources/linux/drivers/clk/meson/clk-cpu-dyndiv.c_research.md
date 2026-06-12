# Research: sources/linux/drivers/clk/meson/clk-cpu-dyndiv.c

## Purpose
Provides a Meson-specific common clock implementation for CPU dynamic dividers. The driver wraps a normal divider calculation with a required hardware sequencing rule: assert the dynamic-update bit before programming the divider field so CPU clock transitions can occur safely.

## Important APIs/Data Structures
- `struct meson_clk_cpu_dyndiv_data`: carries the divider field (`div`) and the dynamic-update field (`dyn`).
- `meson_clk_cpu_dyndiv_recalc_rate()`: converts the register divider value into a CCF-visible output rate.
- `meson_clk_cpu_dyndiv_determine_rate()`: uses generic divider helpers to choose a supported rate.
- `meson_clk_cpu_dyndiv_set_rate()`: writes the Meson-specific update sequence.
- `meson_clk_cpu_dyndiv_ops`: exported `clk_ops` used by SoC clock trees such as the G12 CPU dynamic paths.

## Control Flow
1. `clk_regmap_init` discovers the backing regmap during clock initialization.
2. `recalc_rate` reads the divider field and delegates to `divider_recalc_rate`.
3. `determine_rate` delegates to `divider_determine_rate` using the width from the Meson parameter description.
4. `set_rate` computes the encoded divider value with `divider_get_val`, writes `dyn = 1`, then updates both the divider bits and the dynamic-enable bits in one `regmap_update_bits` call so the update latch is cleared as the new divider lands.

## Dependencies
- Common clock divider helpers from `<linux/clk-provider.h>`.
- Regmap-backed Meson clock wrapper from `clk-regmap.h`.
- Field access helpers such as `meson_parm_read`, `meson_parm_write`, and `SETPMASK` from the Meson parameter infrastructure included via `clk-cpu-dyndiv.h`.

## Integration Points
- Exported under the `CLK_MESON` namespace as `meson_clk_cpu_dyndiv_ops`.
- Referenced by SoC topology files that model dynamic CPU clock legs, notably the G12 family clock controller.
- Works together with notifier-based mux switching in SoC files so CPU rate changes can park on safe parents while the dynamic divider is updated.

## Risks
- This code assumes the hardware contract that writing the `dyn` bit before the divider and then clearing it via the combined mask is sufficient; if a future SoC needs a longer sequence, this generic op would be wrong.
- CPU clock programming is high impact, so bad field descriptions in the caller can hang cores rather than just misclock a peripheral.
- There is no explicit locking in this file; synchronization relies on CCF/regmap usage and higher-level DVFS choreography.

## Test/Build Signals
- Build signals are straightforward: the file exports one `clk_ops` table and links against the regmap/divider helpers.
- Runtime validation comes from CPU DVFS paths successfully changing rates without lockups.
- Failures typically show up as unstable CPU frequency transitions, wrong reported rates, or notifier-driven reparent sequences that never settle correctly.
