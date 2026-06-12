# Research: sources/linux/tools/perf/util/rblist.h

## Purpose
`rblist.h` declares a generic red-black-tree-backed list helper used by perf subsystems for ordered unique collections with caller-defined node payloads.

## Important APIs/data structures
`struct rblist` contains a cached rb root, an entry count, and three callbacks: `node_cmp`, `node_new`, and `node_delete`. The header declares lifecycle, add/remove, lookup, find-or-create, and index access functions, plus inline `rblist__empty` and `rblist__nr_entries`.

## Control flow
Callers initialize the object, set callbacks, insert or find nodes by passing an entry key, remove nodes explicitly, and eventually call `rblist__exit` or `rblist__delete`.

## Dependencies
The header depends on `<linux/rbtree.h>` and `stdbool.h`. Payload structures must embed `struct rb_node` and provide callbacks compatible with the declared function pointer types.

## Integration points
It is included by code needing reusable rb-tree storage without duplicating tree-walk logic. Callers typically wrap `struct rblist` in a domain-specific list struct.

## Risks
The API does not enforce callback initialization, so misuse can crash. Nodes are owned by caller-provided callbacks, and tree operations are not thread-safe. The comparison callback receives an existing rb node and a new lookup key, which must be interpreted consistently.

## Test/build signals
Compile-time checks verify callback signatures. Runtime tests should validate ordering, duplicate behavior, empty/count helpers, and cleanup callback invocation.
