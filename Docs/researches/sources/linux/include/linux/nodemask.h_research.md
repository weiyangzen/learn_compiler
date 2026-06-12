# Research: sources/linux/include/linux/nodemask.h

## Purpose
`nodemask.h` provides the kernel's typed bitmap API for representing sets of NUMA node IDs. It wraps generic bitmap operations in node-specific macros and inline helpers, adds iteration helpers, exposes global node-state masks, and provides allocation helpers for temporary masks when `nodemask_t` would be too large for the stack.

## Important APIs/Data Structures
- `node_set`, `node_clear`, `node_isset`, `node_test_and_set`, `nodes_setall`, and `nodes_clear` mutate or inspect individual node bits.
- `nodes_and`, `nodes_or`, `nodes_xor`, `nodes_andnot`, `nodes_copy`, `nodes_complement`, `nodes_equal`, `nodes_subset`, `nodes_empty`, `nodes_full`, and `nodes_weight` are node-typed wrappers over `bitmap_*`.
- `first_node`, `next_node`, `next_node_in`, `first_unset_node`, and `for_each_node_mask` implement traversal.
- `NODE_MASK_ALL`, `NODE_MASK_NONE`, `nodemask_of_node`, and `nodes_addr` provide constants and raw bitmap access.
- `enum node_states` and `node_states[NR_NODE_STATES]` track `N_POSSIBLE`, `N_ONLINE`, memory, CPU, and generic initiator node sets.

## Control Flow
Most public operations are macros that take lvalue masks, pass their addresses to `__always_inline` helpers, and then call the generic bitmap or bitops primitive. Node iteration starts at `first_node(mask)` and repeatedly advances with `next_node`. State operations use the global `node_states` array when `MAX_NUMNODES > 1`; on single-node builds they collapse to constant-return stubs.

## Dependencies
The header depends on `linux/bitmap.h`, `linux/bitops.h` through `nodemask_types.h`, `linux/minmax.h`, `linux/random.h`, and `linux/threads.h`. User parsing delegates to `bitmap_parse_user()` and `bitmap_parselist()`, while remapping delegates to `bitmap_bitremap()`, `bitmap_remap()`, `bitmap_onto()`, and `bitmap_fold()`.

## Integration Points
NUMA initialization, memory hotplug, scheduler topology, and node sysfs code consume `node_possible_map`, `node_online_map`, `num_online_nodes()`, `for_each_online_node()`, and `numa_map_to_online_node()`. The scratch allocation macros integrate with `kmalloc_node()` and allow large-node-count builds to avoid excessive stack usage.

## Risks
The macro API evaluates lvalue masks by address and assumes valid node indices; callers must guard values from firmware or user input. Build-time `MAX_NUMNODES` changes alter structure size and whether single-node constant stubs are used. Direct `nodes_addr()` access bypasses type safety and can corrupt reserved bits if generic bitmap lengths are not respected.

## Test/Build Signals
Compilation should cover both `MAX_NUMNODES == 1` and multi-node configurations. Runtime signals include correct `/sys/devices/system/node` state, memory hotplug node transitions, `nodelist_parse()` acceptance of node-list strings, and no stack warnings in paths using temporary nodemasks on large `CONFIG_NODES_SHIFT` builds.
