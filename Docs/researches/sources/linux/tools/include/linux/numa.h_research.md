# Research: sources/linux/tools/include/linux/numa.h

## Purpose
Defines minimal NUMA constants and node validity helper for tools builds.

## Important APIs/data structures
`NODES_SHIFT`, `MAX_NUMNODES`, `NUMA_NO_NODE`, and `numa_valid_node(int nid)`.

## Control flow
`NODES_SHIFT` follows `CONFIG_NODES_SHIFT` when defined, otherwise zero. `numa_valid_node` checks the id is nonnegative and below `MAX_NUMNODES`.

## Dependencies
Requires `bool` from surrounding type includes; no direct local type include.

## Integration points
Used by memory and topology-aware code that needs simple NUMA bounds in tools builds.

## Risks
Default configuration permits only node 0. This is a compile-time model, not runtime topology discovery.

## Test/build signals
Compile config variants and unit-check valid/invalid node IDs.
