# Research: sources/linux/drivers/clk/sunxi-ng/ccu_mux.c

## Purpose
This file implements parent-selection logic for SUNXI CCU clocks, including fixed and variable predividers, optional keyed writes, update bits, and notifier-based temporary bypassing during PLL retunes.

## Important APIs/Data Structures
- `ccu_mux_get_prediv()` interprets `CCU_FEATURE_FIXED_PREDIV`, `VARIABLE_PREDIV`, and `ALL_PREDIV`.
- `ccu_mux_helper_apply_prediv()` and `unapply_prediv()` convert between parent rates and effective child-input rates.
- `ccu_mux_helper_determine_rate()` performs parent enumeration and delegates child-specific rounding through a callback.
- `ccu_mux_helper_get_parent()` and `set_parent()` handle register and optional table translation.
- `ccu_mux_notifier_register()` installs the pre/post-rate-change bypass callback described by `struct ccu_mux_nb`.

## Control Flow
- Parent determination either stays on the current parent for `CLK_SET_RATE_NO_REPARENT` clocks or evaluates all parents and chooses the best one with `ccu_is_better_rate()`.
- `set_parent()` optionally injects the key field value `0x16aa0000` and/or `CCU_SUNXI_UPDATE_BIT` before updating mux bits.
- The notifier callback stores the original parent on `PRE_RATE_CHANGE`, switches to `bypass_index`, then restores the original parent on `POST_RATE_CHANGE`, delaying `delay_us` after each event.

## Dependencies
- Linux clock framework, delay helpers, and MMIO.
- Local gate and mux metadata headers.

## Integration Points
- Used directly by mux clocks and indirectly by divider/multiplier/NKM-style clocks that embed mux metadata.
- Notifier support is consumed by the F1C100s CPU clock path in this subset.

## Risks
- Predivider logic is subtle and must remain symmetric across recalc, determine, and set-parent paths.
- Key-field and update-bit handling are entirely feature-driven; wrong metadata will produce silently ineffective writes.
- The notifier assumes the bypass parent is always safe and available.

## Test/Build Signals
- Build signal is exported helper symbols and `ccu_mux_ops`.
- Runtime signals are correct parent reporting, successful parent changes on keyed/update-bit hardware, and stable PLL retunes when notifiers are used.
