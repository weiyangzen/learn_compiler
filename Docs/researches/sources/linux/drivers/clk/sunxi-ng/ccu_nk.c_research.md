# Research: sources/linux/drivers/clk/sunxi-ng/ccu_nk.c

## Purpose
This file implements `clk_ops` for SUNXI CCU N/K clocks, which follow the formula `parent * N * K` with optional gating and fixed post-division.

## Important APIs/Data Structures
- Private `_ccu_nk` stores the search-space bounds and chosen values for `n` and `k`.
- `ccu_nk_find_best()` searches for the best rate not exceeding the target.
- `ccu_nk_recalc_rate()`, `determine_rate()`, and `set_rate()` implement the runtime behavior.
- `ccu_nk_ops` exports the clock operations.

## Control Flow
- Enable/disable/state checks delegate to gate helpers.
- Determine-rate optionally scales the request by `fixed_post_div`, enumerates N/K combinations, and returns the best floor rate.
- Set-rate repeats the search for the current parent, writes both fields under the shared lock, then waits for the hardware lock bit via `ccu_helper_wait_for_lock()`.

## Dependencies
- Linux clock-provider and MMIO helpers.
- Local gate and NK metadata headers.

## Integration Points
- Used by SoC-specific PLL descriptions that expose a two-multiplier topology.
- Depends on `CCU_FEATURE_FIXED_POSTDIV` and lock-bit metadata initialized in `ccu_nk.h` macro users.

## Risks
- Search policy is strictly non-overshooting.
- Wrong lock-bit metadata would leave `set_rate()` either waiting on the wrong bit or skipping required stabilization.

## Test/Build Signals
- Build signal is exported `ccu_nk_ops`.
- Runtime signals are correct reported rates and stable PLL locking after `set_rate()`.
