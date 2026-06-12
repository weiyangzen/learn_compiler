# Research: sources/linux/drivers/gpu/drm/mcde/mcde_clk_div.c

## Purpose
This file implements two common-clock divider providers for the MCDE internal FIFO A and FIFO B clocks. These clock dividers feed display output timing, especially DPI/LCD operation, while sharing MCDE FIFO control registers with display configuration code.

## Important APIs and Data Structures
`struct mcde_clk_div` wraps `struct clk_hw`, a back-pointer to `struct mcde`, the control-register offset, and cached divider bits. `mcde_init_clock_divider()` registers the `fifoa` and `fifob` clock hardware and stores the resulting `struct clk *` handles in `mcde->fifoa_clk` and `mcde->fifob_clk`. `mcde_clk_div_ops` implements enable, recalc, determine-rate, and set-rate.

## Control Flow
`set_rate()` chooses the closest divider and caches the register bits even if hardware is powered off. `enable()` locks `mcde->fifo_crx1_lock`, selects PLL72/LCD as parent, selects internal clocking, applies cached divider bits, and writes the FIFO control register. `recalc_rate()` avoids register access when `mcde->epod` is disabled and returns a default divide-by-two estimate; otherwise it reads bypass/divider fields from hardware. `determine_rate()` tries dividers and parent rates to minimize error.

## Dependencies
The implementation depends on Linux common clock provider APIs, MMIO accessors, regulator state checks, and MCDE register definitions from `mcde_display_regs.h`. It shares `struct mcde` from `mcde_drm.h`, including `lcd_clk`, `epod`, `regs`, and the FIFO register spinlock.

## Integration Points
`mcde_display_init()` calls `mcde_init_clock_divider()`. The DPI enable path in `mcde_display.c` rounds/sets/enables `mcde->fifoa_clk` using these operations. FIFO register access is coordinated with display FIFO setup through `fifo_crx1_lock`.

## Risks
Register access while the EPOD regulator is off is explicitly unsafe, so `recalc_rate()` returns an inferred value. Parent selection is currently fixed to PLL72/LCD and marked as incomplete. Divider encoding is hardware-specific: zero in PCD means divide by two, while BCD bypass means divide by one, so off-by-one mistakes would cause bad pixel clocks.

## Test and Build Signals
Build signals include common-clock provider compilation under `CONFIG_DRM_MCDE`. Runtime signals are DPI mode enable logs showing the FIFO A clock rate, correct panel timing, and absence of register access faults during power transitions.
