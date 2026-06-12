# Research: sources/linux/drivers/clk/clkdev.c

## Purpose
This file implements the generic `clkdev` lookup layer that maps `(dev_id, con_id)` pairs to `struct clk` or `struct clk_hw` instances. It is the bridge between consumer-facing calls like `clk_get()` and the registration-time lookup tables populated by platform clock drivers.

## Important APIs/Data Structures
- `struct clk_lookup` entries are stored in the global `clocks` list protected by `clocks_mutex`.
- `clk_find()`, `clk_find_hw()`, `clk_get()`, and `clk_get_sys()` are the main lookup path.
- `clkdev_add()`, `clkdev_add_table()`, `clkdev_create()`, `clkdev_hw_create()`, `clk_register_clkdev()`, `clk_hw_register_clkdev()`, and `devm_clk_hw_register_clkdev()` are the registration APIs.
- `struct clk_lookup_alloc` embeds a lookup plus bounded `dev_id` and `con_id` storage for dynamically created mappings.

## Control Flow
- Consumer lookup starts at `clk_get()`: it prefers device-tree resolution through `of_clk_get_hw()` when `dev->of_node` exists, then falls back to the global clkdev table.
- Table lookup uses `clk_find()`, which performs fuzzy matching and prefers the most specific mapping in `dev+con > dev-only > con-only` order.
- Dynamic registration paths funnel through `vclkdev_alloc()` and `vclkdev_create()`, then append the entry with `__clkdev_add()`.
- Managed registration uses `devm_add_action_or_reset()` so lookups are automatically dropped at device teardown.

## Dependencies
- Relies on the common clock framework types and helpers from `<linux/clk*.h>` and the internal `"clk.h"`.
- Uses OF helpers for device-tree-first lookup.
- Uses kernel list, mutex, allocation, and error-pointer conventions.

## Integration Points
- Any clock provider can publish legacy name-based lookups without exposing DT-only consumers.
- PSC/PLL style platform drivers use `clk_register_clkdev()` or `clk_hw_register_clkdev()` to bind clocks to device names and connection IDs.
- Consumers using `clk_get()` transparently benefit from either OF or clkdev registration.

## Risks
- Name matching is string-based and bounded; oversized IDs are downgraded to `"bad"` placeholders, preventing matching rather than failing loudly.
- Global list ordering matters for equal-specificity matches because the first best match wins.
- The lookup table is process-global, so bad registrations can create confusing cross-device aliasing.

## Test/Build Signals
- Exports a large API surface (`EXPORT_SYMBOL`/`EXPORT_SYMBOL_GPL`), so link failures in providers or consumers would surface quickly.
- Build coverage comes from almost every non-DT or mixed clock provider using clkdev aliases.
- Runtime validation centers on successful `clk_get()` resolution, managed teardown via `devm_clk_hw_register_clkdev()`, and correct wildcard precedence.
