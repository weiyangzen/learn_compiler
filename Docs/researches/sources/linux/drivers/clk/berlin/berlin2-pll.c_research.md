# Research: sources/linux/drivers/clk/berlin/berlin2-pll.c

## Purpose
Implements a simple read-only Berlin2 PLL clock whose rate is derived from a small register map plus SoC-specific divide tables.

## Important APIs/Data Structures
- `struct berlin2_pll` stores a copied `berlin2_pll_map`, MMIO base, and `clk_hw`.
- `berlin2_pll_recalc_rate()`
- `berlin2_pll_register()`
- Register constants `SPLL_CTRL0` and `SPLL_CTRL1` plus bit masks for feedback, reference, and VCO divider selection.

## Control Flow
Registration copies the init-time PLL map, binds one parent, and registers a plain `clk_hw`. Runtime rate queries read `fbdiv`, `rfdiv`, and VCO divider select, then compute `rate = parent * fbdiv * mult / (rfdiv * vcodiv)`. Zero `rfdiv` or zero `vcodiv` are tolerated by logging a warning and substituting `1`.

## Dependencies
- `berlin2-pll.h` for map format.
- MMIO access and CCF registration.
- Called by Berlin SoC setup files during clock-tree construction.

## Integration Points
- Serves as the root PLL model for `syspll`, `mempll`, and `cpupll` style clocks in Berlin top-level drivers.
- Uses `berlin2_pll_map.mult` and `vcodiv[]` to accommodate SoC family differences without changing code.

## Risks
- The implementation is read-only; if hardware requires dynamic reprogramming, this helper is insufficient.
- Zero-divider recovery keeps the kernel alive but may hide serious hardware misconfiguration by reporting a fallback rate.

## Test/Build Signals
- No tests exist.
- Runtime signal is limited to recalc correctness and warning messages for impossible divider values.
- Build signal is consumption by `bg2.c` and `bg2q.c`.
