# Research: sources/linux/drivers/clk/visconti/pll.c

## Purpose
This file implements the generic Visconti programmable PLL driver: rate-table matching, enable/disable sequencing, and bulk registration for SoC-specific PLL lists.

## Important APIs/Data Structures
- `struct visconti_pll` stores the `clk_hw`, base register pointer, spinlock, copied rate table, and provider back-pointer.
- `visconti_pll_get_params()` reads current hardware state into a temporary `visconti_pll_rate_table`.
- `visconti_get_pll_settings()` and `visconti_get_pll_rate_from_data()` convert between frequencies and rate-table entries.
- `visconti_pll_enable()/disable()` perform the hardware sequence around bypass, config select, PLL enable, and short delays.
- `visconti_register_pll()`, `visconti_register_plls()`, and `visconti_init_pll()` provide the reusable registration layer.

## Control Flow
- SoC code calls `visconti_init_pll()` to allocate provider storage.
- `visconti_register_plls()` iterates a SoC list and registers each programmable PLL.
- Registration copies the supported rate table until the sentinel zero-rate entry, fills a `clk_init_data`, and registers the clock.
- Runtime rate determination walks the table in descending order and clamps to the nearest supported rate not exceeding the request.
- Enable configures default table entry 0, toggles bypass and `PLL_PLLEN`, waits fixed microsecond delays, and then releases bypass.

## Dependencies
- Depends on the common clock framework, MMIO accessors, and rate table descriptors from `pll.h`.

## Integration Points
- Consumed by `pll-tmpv770x.c` for concrete PLL registration.
- Produces `clk_hw` entries stored in `visconti_pll_provider->clk_data`.

## Risks
- `visconti_get_pll_rate_from_data()` uses a `memcmp()` over most of the rate-table struct; layout changes or uninitialized padding would be fragile.
- Enable always reprograms the PLL with the first rate-table entry, which may override bootloader-selected settings.
- There is no lock-status polling; the sequence relies entirely on fixed delays.

## Test/Build Signals
- Build success requires MMIO and common clock framework support.
- Runtime signals are successful registration, stable enable sequencing, and accurate rate-table matching when reading back PLL state.
