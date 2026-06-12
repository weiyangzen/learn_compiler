# Research: sources/linux/drivers/clk/sunxi-ng/ccu_nkmp.c

## Purpose
This file implements `clk_ops` for SUNXI CCU N/K/M/P clocks, using the formula `parent * N * K / M / P` where `P` is encoded as a power-of-two shift.

## Important APIs/Data Structures
- `ccu_nkmp_calc_rate()` performs the main arithmetic using `u64` and `do_div()`.
- Private `_ccu_nkmp` holds the search bounds and chosen factors.
- `ccu_nkmp_find_best()` searches all factor combinations, treating `P` as powers of two.
- `ccu_nkmp_ops` exports gate and rate operations.

## Control Flow
- Determine-rate optionally clamps to `max_rate`, adjusts for `fixed_post_div`, then searches the factor space.
- Recalc reads raw fields, expands the P field as `1 << p`, and computes the resulting rate.
- Set-rate computes masks carefully, explicitly handling zero-width fields to avoid undefined `GENMASK()` behavior, then writes N/K/M/P under the shared lock and waits for lock.

## Dependencies
- Linux clock-provider and MMIO helpers.
- Local gate and NKMP metadata headers.

## Integration Points
- Used by SoC-specific CCU PLL declarations such as CPU/peripheral PLLs that need four factors.
- Depends on correct lock/post-divider/max-rate metadata from the declarative layer.

## Risks
- The power-of-two interpretation of `P` is encoded in both search and write paths; any hardware with arithmetic P semantics would need a different class.
- Zero-width field handling is manual and easy to regress.

## Test/Build Signals
- Build signal is exported `ccu_nkmp_ops`.
- Runtime signals are correct rate calculation for four-factor PLLs and stable hardware lock after programming.
