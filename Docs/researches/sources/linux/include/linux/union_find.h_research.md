# Research: sources/linux/include/linux/union_find.h

## Purpose
This header exposes a small disjoint-set union data structure for kernel code that needs efficient equivalence-class tracking.

## Important APIs/Data Structures
`struct uf_node` stores a parent pointer and rank. `UF_INIT_NODE` supports static initialization, `uf_node_init` initializes a node dynamically, and external APIs `uf_find` and `uf_union` implement root lookup and set merging.

## Control Flow
Initialization makes each node its own parent with rank zero. `uf_find` returns the representative root; `uf_union` merges the sets for two nodes, likely using rank/path-compression behavior in the implementation.

## Dependencies
This header has no includes and relies only on basic C pointer/integer types.

## Integration Points
Callers embed `struct uf_node` in higher-level objects and use root identity to detect or merge related components.

## Risks
Nodes must be initialized before use. The header does not declare locking, so concurrent union/find users need external synchronization.

## Test/Build Signals
Build signals are users embedding the node type. Runtime tests should verify root stability, union idempotence, rank behavior, and concurrent caller locking where applicable.
