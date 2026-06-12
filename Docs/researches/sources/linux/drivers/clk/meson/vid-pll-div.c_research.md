# Research: sources/linux/drivers/clk/meson/vid-pll-div.c

## Purpose
This helper implements read-only rate calculation for an Amlogic video PLL fractional divider block. Rather than exposing a generic arithmetic divider, it decodes a finite table of vendor-provided `(val, sel)` encodings into effective rational divisors used for common video clock frequencies.

## Important APIs/Data Structures
The core data structure is the private `struct vid_pll_div`, which maps hardware fields `shift_val` and `shift_sel` to a numerator/denominator pair (`multiplier`, `divider`). The hardware-facing configuration comes from `struct meson_vid_pll_div_data` in `vid-pll-div.h`. The exported interface is `meson_vid_pll_div_ro_ops`.

## Control Flow
`meson_vid_pll_div_recalc_rate()` reads the `val` and `sel` bitfields via `meson_parm_read()`, looks up the matching entry in `vid_pll_div_table[]`, and computes the output rate as `parent_rate * multiplier / divider`. If the encoding is unknown or malformed, it returns zero and logs a debug message. The only other active behavior is `.init = clk_regmap_init`, so the module is intentionally passive and read-only.

## Dependencies
The file depends on the Linux clock framework, Meson regmap support, and the field descriptors declared in `vid-pll-div.h`. It exports into the `CLK_MESON` namespace for other Meson clock providers to use.

## Integration Points
Controller files such as `s4-peripherals.c` instantiate `clk_regmap` nodes whose data points to `meson_vid_pll_div_data` and whose ops point here. The parent is typically a writable HDMI or video PLL, while this helper only reports the derived fractional rate.

## Risks
The implementation is table-limited: hardware encodings outside `vid_pll_div_table[]` are treated as invalid even if the silicon supports more combinations. Because it is read-only, callers cannot repair bad encodings through the framework. Also, returning zero on invalid state can cascade into confusing downstream rate summaries if board firmware or another driver programs unexpected values.

## Test/Build Signals
Build signals are successful export of `meson_vid_pll_div_ro_ops` and linkage into Meson clock providers. Runtime validation should compare `clk_summary` output for `vid_pll_div`-style nodes against expected video mode rates for known table entries such as /2, /2.5, /3, /3.5, /6.25, and /15. Invalid encodings should be rare and visible through debug logging or obviously broken display timings.
