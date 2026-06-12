# Research: sources/linux/drivers/clk/mvebu/armada-38x.c

## Purpose
- Describes Armada 38x core-clock decoding and peripheral gating using the shared MVEBU helper layer.

## Important APIs/Data Structures
- `armada_38x_coreclk_ratios[]` names `l2clk` and `ddrclk`.
- `armada_38x_get_tclk_freq()`, `armada_38x_get_cpu_freq()`, and `armada_38x_get_clk_ratio()` decode SAR fields.
- `armada_38x_gating_desc[]` lists the peripheral gates and their bit indices.

## Control Flow
- `armada_38x_coreclk_init()` registers core clocks.
- `armada_38x_clk_gating_init()` separately registers the gateable peripheral clocks.

## Dependencies
- Uses shared helper infrastructure from `common.h/common.c`.

## Integration Points
- Registered with `CLK_OF_DECLARE()` for `marvell,armada-380-core-clock` and `marvell,armada-380-gating-clock`.

## Risks
- The CPU-frequency table has unsupported zero entries; unexpected SAR encodings yield unusable root rates.
- Gate names are exported as global clock names, so integration relies on stable naming.

## Test/Build Signals
- Build signal: data-centric early-init file with no runtime probe lifecycle.
- Runtime signal: unsupported CPU frequency selections are logged.
