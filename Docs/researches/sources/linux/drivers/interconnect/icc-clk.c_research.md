# Research: sources/linux/drivers/interconnect/icc-clk.c

## Purpose
`icc-clk.c` adapts common clock framework clocks into simple interconnect providers. It lets interconnect consumers vote for a bandwidth path that turns into clock enable/disable and rate changes.

## Important APIs/Data Structures
The file defines `struct icc_clk_node` with a `struct clk *` and enabled flag, and `struct icc_clk_provider`, which embeds `struct icc_provider` plus a counted array of clock nodes. Public exports are `icc_clk_register()`, `devm_icc_clk_register()`, and `icc_clk_unregister()`. Provider callbacks are `icc_clk_set()` and `icc_clk_get_bw()`.

## Control Flow
`icc_clk_register()` allocates onecell data and provider-private storage, initializes a provider using `icc_std_aggregate` and `of_icc_xlate_onecell`, then creates two interconnect nodes per clock: a master node carrying clock data and a slave node without data. Each master links to its slave. Provider registration happens after the full node set is built; failures remove created nodes. During `set()`, zero peak bandwidth disables a prepared clock, while nonzero peak bandwidth enables it if necessary and calls `clk_set_rate()` after converting interconnect units to bps.

## Dependencies
The file depends on `<linux/clk.h>`, `interconnect-clk.h` for `struct icc_clk_data`, and the core provider APIs. It relies on `icc_units_to_bps()` and `Bps_to_icc()` unit conversion helpers.

## Integration Points
Clock-backed providers can be registered by device drivers that want bandwidth voting semantics without a dedicated bus controller. Device tree consumers resolve nodes through the onecell xlate table populated by this file.

## Risks
Only the master node stores clock data, so paths must exercise the master-to-slave pair as constructed. `clk_set_rate()` errors propagate through `icc_set_bw()` and can trigger framework rollback. Unregister disables any clock still marked enabled, but external clock ownership must still be represented correctly by the provider user.

## Test/Build Signals
The module exports GPL symbols and declares GPL metadata. Build coverage depends on users of `CONFIG_INTERCONNECT_CLK` or equivalent include paths in the broader kernel configuration; this subset has no direct KUnit for clock-backed providers.
