# Research: sources/linux/drivers/clk/at91/clk-sam9x60-pll.c

## Purpose
This file implements the newer sam9x60-style fractional and divider PLL blocks used by SAM9x60, SAM9X7, and related Microchip AT91 SoCs. It covers live parent-rate-aware PLL programming, optional UTMI analog bring-up, divider notifiers, and context preservation.

## Important APIs/Data Structures
- `struct sam9x60_pll_core` holds the shared regmap, spinlock, characteristics, layout, `clk_hw`, and PLL ID.
- `struct sam9x60_frac` and `struct sam9x60_div` extend that core with fractional or divider-specific cached state and PM snapshots.
- `sam9x60_frac_pll_compute_mul_frac()` and `sam9x60_div_pll_compute_div()` are the key search helpers for output selection.
- `sam9x60_frac_pll_set()` and `sam9x60_div_pll_set_div()` are the low-level hardware programming helpers, using `PLL_UPDT`, `PLL_CTRL0/1`, and `PLL_ACR`.
- Public constructors are `sam9x60_clk_register_frac_pll()` and `sam9x60_clk_register_div_pll()`.

## Control Flow
- Fractional PLLs compute `mul` and `frac` within the permitted core-output range, program recommended `PLL_ACR` values, optionally enable UTMI bandgap/regulator support for UPLL, assert update bits, and poll for lock.
- Divider PLLs either expose a programmable divider or a fixed divide-by-2 view depending on `layout->div2`, and use `PLL_CTRL0` plus `PLL_UPDT` to commit changes.
- `*_determine_rate()` methods return the closest achievable value while updating `req->best_parent_rate` when parent rounding is needed.
- When `CLK_SET_RATE_GATE` is not used, alternate `set_rate_chg` paths program hardware immediately so live parent consumers can retune without waiting for re-enable.
- A global notifier path can preemptively force one divider PLL to a safe divider before its parent fractional PLL changes rate, avoiding transient overclocking of downstream domains.

## Dependencies
- Linux common clock framework, rate-change notifiers, regmap, and bitfield helpers.
- The newer AT91 PMC PLL register block (`PLL_CTRL0/1`, `PLL_UPDT`, `PLL_ACR`, `PLL_ISR0`).
- SoC-supplied `clk_pll_characteristics` and `clk_pll_layout` structures from `sam9x60.c` and `sam9x7.c`.
- Shared PMC PLL spinlocks created in SoC setup files.

## Integration Points
- This driver is the PLL backend for `sam9x60.c` and `sam9x7.c`, replacing the older `clk-pll.c` implementation for those SoCs.
- Safe-divider notifier support is intended to cooperate with master/divider domains that must not see transient overclock during PLL retunes.
- UPLL-specific analog sequencing here feeds into USB and UTMI clock trees built elsewhere.
- The constructors can seed PLL state from already-programmed bootloader hardware, which is important for early CPU-critical clock paths.

## Risks
- This file is highly stateful and performance-critical: cached `mul/frac/div` fields, hardware live updates, and notifier-driven temporary divider changes all have to stay coherent.
- Only one safe-divider-managed divider PLL is supported via the single global `notifier_div` pointer.
- Fractional and divider update sequences depend on correct `PLL_UPDT` ID selection and update ordering; a wrong sequence can target the wrong PLL instance.
- Busy-wait lock polling and analog UTMI bring-up steps make hardware misconfiguration or unsupported input frequencies especially disruptive.

## Test/Build Signals
- Build signal: the file must compile with the newer PMC PLL register definitions and notifier APIs enabled.
- Runtime signal: lock bits in `AT91_PMC_PLL_ISR0` should track successful prepare operations for each PLL ID.
- Integration signal: sam9x60/sam9x7 SoC setup should be able to register both fractional and divider outputs, preserve bootloader state, and round parent-assisted rates correctly.
- Reparent/rate-change signal: safe-divider notifiers should visibly switch divider state before parent PLL retunes on systems that register a nonzero `safe_div`.
