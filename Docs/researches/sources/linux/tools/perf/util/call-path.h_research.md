# Research: sources/linux/tools/perf/util/call-path.h

## Purpose
Defines the call path tree data structures and public allocation/lookup APIs.

## Important APIs/data structures
- `struct call_path` stores parent, symbol or IP, db id, kernel flag, rb node, and child tree.
- `struct call_path_block` and `struct call_path_root` implement block allocation for many nodes.
- Constants define a 256-node allocation block.

## Control flow
No executable flow in the header; it describes the structures used by `call-path.c`.

## Dependencies
Uses Linux types and rbtree declarations plus forward `struct symbol` usage.

## Integration points
Included by perf call graph/export components that need context-sensitive call path nodes.

## Risks
The block allocator API means individual nodes are not freed separately. Consumers must not assume symbol pointer ordering is portable across runs.

## Test/build signals
Build should validate struct visibility for users; behavior is tested through `call-path.c`.
