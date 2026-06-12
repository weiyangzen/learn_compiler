# Research: sources/linux/tools/perf/util/strfilter.h

## Purpose

`strfilter.h` declares a general-purpose boolean glob filter for perf utility code.

## Important APIs and Data Structures

`struct strfilter_node` represents an expression tree node with left/right branches and an operator or glob rule pointer. `struct strfilter` owns the root node. Public APIs create filters, append rules by OR or AND, compare candidate strings, delete filters, and reconstruct a rule string.

## Control Flow

Callers parse an initial rule with `strfilter__new()`, optionally extend the filter with `strfilter__or()` or `strfilter__and()`, evaluate strings with `strfilter__compare()`, and free the tree with `strfilter__delete()`. Error reporting from parse APIs points into the original rule string when syntax fails.

## Dependencies

The header depends on Linux list declarations and `<stdbool.h>`. The list include is not used directly by the visible structures but is part of the surrounding perf utility include style.

## Integration Points

The filter API is reusable by perf components that accept glob-like include/exclude rules. It depends on `string.c` glob semantics through the implementation.

## Risks

The tree fields are exposed, so external mutation can break parser ownership assumptions. The reconstructed string returned by `strfilter__string()` is heap allocated. The header comment names `strfilter__add` for the AND operation, while the actual declared function is `strfilter__and()`.

## Test and Build Signals

Signals include successful parser users compiling against the declared functions, AND/OR append behavior, deletion without leaks, and candidate matching consistent with `strglobmatch()`.
