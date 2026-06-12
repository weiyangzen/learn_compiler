# Research: sources/linux/drivers/clk/berlin/berlin2-avpll.c

## Purpose
Implements Marvell Berlin2 audio/video PLL support by splitting an AVPLL into a VCO clock plus up to eight channel clocks. The file models unusual register layouts and hardware quirks instead of using generic PLL helpers.

## Important APIs/Data Structures
- `struct berlin2_avpll_vco` and `struct berlin2_avpll_channel`.
- VCO ops: enable/disable/is_enabled/recalc in `berlin2_avpll_vco_ops`.
- Channel ops: enable/disable/is_enabled/recalc in `berlin2_avpll_channel_ops`.
- Exported registration helpers: `berlin2_avpll_vco_register()` and `berlin2_avpll_channel_register()`.
- Quirk flags from `berlin2-avpll.h`, especially bit-shift and channel-scramble handling.

## Control Flow
Registration allocates a per-clock wrapper, stores the base pointer and quirk flags, fills `clk_init_data`, and calls `clk_hw_register()`. Runtime recalc for the VCO computes `Fvco = Fref * fbdiv / refdiv`. Channel recalc first checks whether DPLL is enabled, then derives the effective divider from sync registers and several optional divider stages (HDMI, AV1, AV2, AV3). Enable/disable paths write channel-specific power bits, except channel 8, which is treated specially.

## Dependencies
- MMIO access, CCF registration, and OF-init consumers.
- Quirk definitions from `berlin2-avpll.h`.
- Called by SoC glue such as `bg2.c`.

## Integration Points
- Used to register `avpll_vcoA/B` and `avpll_a1..a8` / `avpll_b1..b8` style clocks in Berlin top-level setup.
- Provides the only interpretation layer for AVPLL channel numbering and scramble quirks.

## Risks
- The register model is heavily reverse-engineered; comments explicitly call out unknown or irregular hardware.
- Channel-divider decoding is complex and index-dependent, making off-by-one mistakes or undocumented variants likely failure points.
- Allocation uses unmanaged `kzalloc`, and the file exposes no explicit unregister/free helpers.

## Test/Build Signals
- No tests are present.
- Runtime signals are successful registration and reasonable recalc rates for VCO/channel clocks.
- Build signal is the exported registration API consumed by Berlin SoC setup files.
