# Research: sources/linux/drivers/clk/clk-conf.c

## Purpose
Parses DT `assigned-clocks`, `assigned-clock-parents`, and `assigned-clock-rates` properties and applies those defaults during device initialization.

## Important APIs/data structures
- `__set_clk_parents()` reparents clocks listed in `assigned-clock-parents`.
- `__set_clk_rates()` applies 32-bit or 64-bit assigned rates from DT arrays.
- `of_clk_set_defaults()` is the exported orchestration entry point.

## Control flow
- Parent application walks `assigned-clock-parents`, resolves each parent and target clock through OF provider lookups, and calls `clk_set_parent()`.
- Rate application supports both `assigned-clock-rates` and `assigned-clock-rates-u64`, allocating temporary arrays and iterating the matching `assigned-clocks` entries.
- Both helpers stop early with success when they detect that the target node is itself the clock supplier and `clk_supplier` is false, avoiding self-referential deadlocks.
- Null phandles are explicitly skipped with `-ENOENT`.

## Dependencies
- OF phandle parsing and provider lookup helpers.
- Standard CCF consumer calls such as `clk_set_parent()`, `clk_set_rate()`, and `clk_get_rate()`.
- Temporary heap allocation for rate arrays.

## Integration points
- Exported through `EXPORT_SYMBOL_GPL(of_clk_set_defaults)`.
- Commonly invoked by OF-based subsystems during probe or clock-provider bring-up.

## Risks
- Ordering matters: parent changes are attempted before rate changes, so bad parent assignments can cascade into rate failures.
- The code logs warnings for missing clocks but returns deferral errors immediately, which is correct but can produce noisy boot output on dependency-heavy systems.
- Returning early when the node is also a supplier avoids recursion, but it can also leave later independent assignments unapplied if the DT mixes self-supplied and external clocks.

## Test/build signals
- No standalone tests are present.
- Build/runtime signal is the exported symbol and successful application of assigned-clock properties during boot.
