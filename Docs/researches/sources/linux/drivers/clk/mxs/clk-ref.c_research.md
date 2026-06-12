# Research: sources/linux/drivers/clk/mxs/clk-ref.c

## Purpose
Provides the MXS reference clock type, which combines per-channel gating with a small fractional divider field shared four ways inside a single register.

## Important APIs/Data Structures
- `struct clk_ref` captures the shared register base and the reference-clock slot index within that register.
- `clk_ref_enable()` and `clk_ref_disable()` manipulate the slot-specific gate bit.
- `clk_ref_recalc_rate()` implements the hardware formula `parent * 18 / frac`.
- `clk_ref_determine_rate()` and `clk_ref_set_rate()` clamp the encoded fraction into the valid hardware range `18..35`.
- `mxs_clk_ref()` constructs the clock object for a named slot.

## Control Flow
Registration is straightforward. Once active, rate determination computes the closest legal fraction, `set_rate` writes only the relevant 6-bit field for the chosen slot under `mxs_lock`, and recalc reads the same field back for consumer queries.

## Dependencies
Depends on MXS SET/CLR conventions for the gate bit, the shared `mxs_lock`, and CCF rate-request plumbing.

## Integration Points
i.MX23 and i.MX28 use these clocks as the main PLL-derived references such as `ref_cpu`, `ref_emi`, `ref_pix`, `ref_io*`, and `ref_gpmi`.

## Risks
Four logical clocks share a single MMIO register, so incorrect slot indexing corrupts sibling rates. The rate model only supports the documented `18..35` fraction range; out-of-range requests are silently normalized rather than rejected.

## Test/Build Signals
Build coverage is any MXS clock tree build. Runtime checks include correct derived reference rates from a known PLL parent and successful concurrent use of multiple reference clocks sharing the same FRAC register.
