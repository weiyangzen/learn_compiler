# Research: sources/linux/tools/perf/util/intlist.h

## Purpose
Declares the integer rblist wrapper and iteration helpers for ordered integer sets.

## Important APIs/Data Structures
Defines `struct int_node` with an rb node, integer value `i`, and caller-private pointer; `struct intlist` embeds `struct rblist`. Declares lifecycle/mutation/search APIs and inline helpers for membership, emptiness, count, first/next, and iteration macros.

## Control Flow
Callers create an intlist, add or find values, iterate with cached-rbtree order, optionally attach metadata to `priv`, and delete the list to release all nodes.

## Dependencies
Depends on Linux rbtree and bool support plus perf `rblist.h`.

## Integration Points
Acts as a reusable utility for command filters and small integer sets across perf utility code.

## Risks
Iteration macros evaluate `intlist__next()` on the cursor and require care with NULL handling and deletion. The `priv` field is caller-owned and is not freed by intlist cleanup.

## Test/Build Signals
Header compile signals include no missing inline dependencies and correct macro expansion in users. Tests should include safe deletion during iteration and `intlist__nr_entries()` consistency after add/remove operations.
