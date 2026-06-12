# Research: sources/linux/drivers/clk/meson/clk-phase.c

## Purpose
Implements Meson regmap-backed phase-control clock types. Besides a standard single-phase clock, it provides two audio-focused variants: a tri-phase clock that keeps three phase fields synchronized, and a special inverter clock that mirrors phase state into a separate word-select bit.

## Important APIs/Data Structures
- `struct meson_clk_phase_data`, `struct meson_clk_triphase_data`, `struct meson_sclk_ws_inv_data`: field-description carriers defined in `clk-phase.h`.
- `meson_clk_degrees_from_val()` and `meson_clk_degrees_to_val()`: translate between hardware step values and human-facing degrees.
- `meson_clk_phase_ops`: standard single-phase `get_phase` and `set_phase`.
- `meson_clk_triphase_ops`: phase control for audio clocks where `ph0`, `ph1`, and `ph2` must track together.
- `meson_sclk_ws_inv_ops`: phase control that also writes the opposite value into the `ws` bit.

## Control Flow
1. Single-phase clocks call `clk_regmap_init`, then `get_phase` reads one field and converts it to degrees; `set_phase` converts requested degrees back to a register value and writes it.
2. Tri-phase clocks use a custom init path that first runs `clk_regmap_init`, reads `ph0`, and copies it into `ph1` and `ph2` so all outputs start synchronized.
3. Tri-phase `set_phase` writes the same encoded value to all three phase registers.
4. The `sclk/ws` inverter clock similarly synchronizes at init, but mirrors `ph` into `ws` with opposite polarity and preserves that relationship on every phase change.

## Dependencies
- Common clock framework phase callbacks from `<linux/clk-provider.h>`.
- Meson regmap wrapper from `clk-regmap.h`.
- Register-field descriptions from `clk-phase.h` and shared `parm` helpers.

## Integration Points
- Exported under `CLK_MESON` for use by Meson audio clock topologies.
- Designed to plug into clock-tree descriptions that want phase control visible through the generic CCF `get_phase` / `set_phase` API.
- The tri-phase and `ws` variants explicitly target audio-controller layouts where multiple related phase bits must remain coherent.

## Risks
- Phase resolution is quantized to `360 / (1 << width)`; consumers requesting arbitrary degrees will be rounded.
- The code intentionally wraps values that round to 360 degrees back into the valid bitfield range, which is correct for modular phase but can surprise callers expecting saturation.
- The audio-specific helpers assume mirrored updates are always desired; they are unsuitable for hardware where those phase fields may legitimately diverge.

## Test/Build Signals
- Build signals are export of three ops tables and successful compilation against regmap helpers.
- Runtime validation comes from audio drivers observing correct phase reporting and coherent stereo/TDM timing.
- Regressions typically show up as audio framing issues, swapped/inverted word-select behavior, or inconsistent phase reads after init.
