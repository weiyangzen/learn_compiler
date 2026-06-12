# Research: sources/linux/drivers/clk/sunxi-ng/ccu-sun9i-a80.c

## Purpose
This is the main A80 CCU driver. It declares the primary PLLs, CPU cluster clocks, bus/interconnect clocks, peripheral/module clocks, reset mappings, and the probe-time hardware sanitization needed before generic registration.

## Important APIs/Data Structures
- Large sets of `struct ccu_mult`, `struct ccu_nm`, `struct ccu_nkmp`, `struct ccu_div`, `struct ccu_mp`, `struct ccu_mux`, and gate objects model the full register block.
- `sun9i_a80_ccu_clks[]`, `sun9i_a80_hw_clks`, and `sun9i_a80_ccu_resets[]` provide the exported topology.
- `sun9i_a80_ccu_desc` is the generic registration descriptor.
- `sun9i_a80_cpu_pll_fixup()` is a hardware-specific helper that normalizes CPU PLL settings.

## Control Flow
- Static initializers build the entire clock tree with register offsets and helper ops.
- `sun9i_a80_ccu_probe()` maps the register block, then performs two critical fixups before registration.
- It forces Audio PLL divider bits `d1` and `d2` low.
- It calls `sun9i_a80_cpu_pll_fixup()` for both CPU cluster PLL registers, which clears the P divider and resets N to 17 when P was active.
- Final publication uses `devm_sunxi_ccu_probe()`.

## Dependencies
- Linux clock/provider, platform, and MMIO APIs.
- Local CCU helper subsystems for divisors, muxes, gates, PLL formulas, resets, and phase clocks.
- ID definitions from `ccu-sun9i-a80.h`.

## Integration Points
- Matches `allwinner,sun9i-a80-ccu`.
- Supplies most SoC-wide clocks and resets to A80 consumers, while separate DE/USB/legacy blocks consume or complement parts of this tree.
- Depends on the common CCU framework for registration, provider publication, and reset controller wiring.

## Risks
- Probe rewrites live PLL configuration; if firmware or secondary software relies on previous values, behavior can change abruptly.
- The file is large and index-heavy, so ID/table drift is a real maintenance hazard.
- CPU PLL fixup intentionally trades exact preservation for a known-safe reset-like configuration; that is robust, but not transparent.

## Test/Build Signals
- Build signal is successful compilation of a large number of helper macro expansions and array initializers.
- Runtime signals include successful probe and stable CPU/audio/peripheral behavior after fixups.
- Clock-tree regressions would surface as consumer probe failures, wrong rates, or instability in CPU/display/audio paths.
