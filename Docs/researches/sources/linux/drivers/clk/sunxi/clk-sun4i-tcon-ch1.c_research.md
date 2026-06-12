# Research: sources/linux/drivers/clk/sunxi/clk-sun4i-tcon-ch1.c

## Purpose
Implements a custom Common Clock Framework (CCF) clock for the Allwinner TCON channel 1 output path. It exposes a clock that combines two hardware gates, a parent mux, a divider, and an optional half-rate stage for display timing generation.

## Important APIs/data structures
- `struct tcon_ch1_clk`: owns `clk_hw`, register base, and a private spinlock.
- `tcon_ch1_calc_divider()`: searches valid divider and half-rate combinations.
- `tcon_ch1_determine_rate()`: evaluates every parent clock and picks the closest achievable rate not above the request.
- `tcon_ch1_ops`: wires enable/disable, parent switching, and rate callbacks into CCF.
- `tcon_ch1_setup()`: OF init hook registered by `CLK_OF_DECLARE`.

## Control flow
Boot-time registration starts in `tcon_ch1_setup()`: map registers, collect exactly four parent names, allocate `struct tcon_ch1_clk`, register the clock, then publish it through `of_clk_add_provider()`. At runtime, CCF calls into `tcon_ch1_enable()` and `tcon_ch1_disable()` to flip both SCLK1 and SCLK2 gate bits together. Parent changes go through `tcon_ch1_set_parent()`. Rate selection uses `tcon_ch1_determine_rate()` plus `tcon_ch1_set_rate()`, which computes the best divider/half-bit combination and writes it under lock.

## Dependencies
- Linux CCF headers and APIs from `linux/clk-provider.h`.
- DT/OF helpers such as `of_clk_parent_fill()`, `of_io_request_and_map()`, and `of_clk_add_provider()`.
- MMIO helpers `readl()`/`writel()` and IRQ-safe spinlocks.

## Integration points
- Consumed by DT nodes compatible with `allwinner,sun4i-a10-tcon-ch1-clk`.
- Exposes a simple OF clock provider for downstream display blocks.
- Uses `CLK_SET_RATE_PARENT`, so rate decisions can propagate upward to parents.

## Risks
- `tcon_ch1_get_parent()` appears suspicious: it masks with `reg >> TCON_CH1_SCLK2_MUX_MASK` instead of `TCON_CH1_SCLK2_MUX_MASK`, which could misread the parent index.
- Error paths manually unmap and release the MMIO region; any mismatch with OF mapping semantics would be fragile.
- The divider search only considers a small fixed space and always rounds down, so callers may observe lower-than-requested pixel clocks.

## Test/build signals
- Built through static OF init via `CLK_OF_DECLARE`, not a platform driver.
- No local tests or assertions beyond `WARN_ON()`/`pr_err()`.
- Useful validation signals are successful registration, correct parent selection in DT, and stable display clocking under rate changes.
