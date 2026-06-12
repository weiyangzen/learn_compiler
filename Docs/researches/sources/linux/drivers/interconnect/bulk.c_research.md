# Research: sources/linux/drivers/interconnect/bulk.c

## Purpose
`bulk.c` provides convenience wrappers for consumers that need to acquire, release, enable, disable, or vote bandwidth on several interconnect paths as one logical set. It does not define a provider; it layers error handling and device-managed lifetime over the core consumer APIs from `core.c`.

## Important APIs/Data Structures
The exported APIs are `of_icc_bulk_get()`, `icc_bulk_put()`, `icc_bulk_set_bw()`, `icc_bulk_enable()`, `icc_bulk_disable()`, and `devm_of_icc_bulk_get()`. All operate on arrays of `struct icc_bulk_data`, whose entries carry a path name, `struct icc_path *`, and average/peak bandwidth. `struct icc_bulk_devres` stores the array pointer and count for devres cleanup.

## Control Flow
`of_icc_bulk_get()` loops over requested names, calls `of_icc_get()`, stores paths, and unwinds already-acquired entries through `icc_bulk_put()` on failure. `icc_bulk_set_bw()` applies votes sequentially and returns on the first `icc_set_bw()` error. `icc_bulk_enable()` similarly enables paths and rolls back previously enabled paths through `icc_bulk_disable()` if a later enable fails. `devm_of_icc_bulk_get()` allocates devres, performs the normal get operation, and registers a release callback only after all paths were acquired.

## Dependencies
The file depends on the generic interconnect consumer API (`of_icc_get()`, `icc_put()`, `icc_set_bw()`, `icc_enable()`, `icc_disable()`), kernel devres helpers, and normal error-pointer conventions.

## Integration Points
Consumer drivers use this file when their device tree node exposes multiple named `interconnects`. It integrates directly with `core.c` path lookup and with provider `set()` callbacks reached through `icc_set_bw()`.

## Risks
`icc_bulk_set_bw()` does not roll back earlier bandwidth updates if a later path fails, so callers may observe partial votes. The functions assume the caller-provided array remains valid for devres lifetime. NULL paths are accepted because the core API treats missing optional interconnects as no-ops.

## Test/Build Signals
The symbols are GPL-exported for modules. `icc-kunit.c` exercises `icc_bulk_set_bw()`, `icc_bulk_enable()`, and `icc_bulk_disable()` with mock paths and verifies aggregation changes on enable/disable.
