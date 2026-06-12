# Research: sources/linux/tools/testing/radix-tree/test.h

## Purpose
Declares the shared data structures and helper APIs used by the radix-tree user-space test programs.

## Important APIs/Data Structures
Defines `struct item` with `rcu_head`, `index`, and `order`. Declares item lifecycle helpers, scan helpers, tag utilities, suite entry points (`xarray_tests()`, `tag_check()`, `multiorder_checks()`, `idr_checks()`, `ida_tests()`), and radix-tree internal inspection helpers.

## Control Flow
The header has no runtime flow; it establishes contracts between test modules and shared helpers.

## Dependencies
Depends on `linux/gfp.h`, `linux/types.h`, and `linux/radix-tree.h`.

## Integration Points
Included by radix-tree tests and regressions. It bridges public test programs with the shared helper implementation in `test.c` and with shim-exposed radix-tree internals.

## Risks
Prototype drift between this header and implementation will break builds. `item_kill_tree()` is declared with `struct radix_tree_root *` while implemented against `struct xarray *`, relying on compatible types in this harness.

## Test/Build Signals
Compiler warnings/errors are the main signal for API mismatch. Runtime test entry points are linked from other files.
