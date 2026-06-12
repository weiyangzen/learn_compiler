# Research: sources/linux/drivers/clk/meson/vclk.h

## Purpose
This header defines the per-clock configuration structures for the Meson video-clock helper ops implemented in `vclk.c`. It captures the extra reset and enable metadata that generic Linux gate/divider descriptors do not model directly.

## Important APIs/Data Structures
`struct meson_vclk_gate_data` describes a gate with separate enable and reset fields plus gate-style flags. `struct meson_vclk_div_data` extends that idea for dividers by adding a divider field, enable field, reset field, optional `clk_div_table`, and divider flags. The header also declares `meson_vclk_gate_ops` and `meson_vclk_div_ops`.

## Control Flow
The header itself contains no control flow. Instead, controller files populate one of the structures here, attach it to a `clk_regmap`, and allow `vclk.c` to interpret the fields during `init`, rate calculations, enable, disable, and reset sequencing.

## Dependencies
It includes `clk-regmap.h` because these payloads are intended for regmap-backed Meson clocks, and `parm.h` for the bitfield descriptors. The comments also document how the `flags` fields map to generic `clk_gate` and `clk_divider` semantics, except for hiword-mask behavior.

## Integration Points
Meson display or video clock controller sources include this header when they need the specialized VCLK gate/divider behavior. The structures are consumed only when paired with the exported ops from `vclk.c`.

## Risks
Because these are thin data carriers, the main risk is semantic mismatch: using generic clock ops with these structures, or assigning `meson_vclk_*_ops` to a `clk_regmap` whose bitfield layout does not match the structure. The flags comments matter because unsupported flag assumptions, especially hiword-mask handling, could cause hard-to-find write bugs.

## Test/Build Signals
Build-time validation is limited to successful inclusion and symbol resolution against `vclk.c`. Runtime correctness is determined by downstream controller files: proper enable/reset sequencing, expected divider programming, and reliable interaction with display/video consumers.
