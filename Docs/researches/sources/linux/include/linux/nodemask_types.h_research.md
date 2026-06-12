# Research: sources/linux/include/linux/nodemask_types.h

## Purpose
`nodemask_types.h` defines the fundamental NUMA node-mask type and constants used by `nodemask.h` and NUMA-aware subsystems. It is intentionally small so other headers can refer to `nodemask_t` without pulling in the full nodemask operation API.

## Important APIs/Data Structures
- `NODES_SHIFT` comes from `CONFIG_NODES_SHIFT` or defaults to zero.
- `MAX_NUMNODES` is `1 << NODES_SHIFT`.
- `NUMA_NO_NODE` is the sentinel node ID `-1`.
- `nodemask_t` is a structure containing `DECLARE_BITMAP(bits, MAX_NUMNODES)`.

## Control Flow
There is no runtime control flow. Preprocessor configuration decides the maximum node count, and the bitmap declaration expands into enough `unsigned long` storage for that count.

## Dependencies
The header depends only on `linux/bitops.h` for `DECLARE_BITMAP`. It is consumed by `linux/nodemask.h`, NUMA memory initialization headers, scheduler code, and any subsystem that needs to store or pass node sets.

## Integration Points
`nodemask_t` is the common ABI between generic bitmap code and node-specific code. The `MAX_NUMNODES` constant controls array sizes, loop bounds, global node state storage, and compile-time single-node fast paths elsewhere.

## Risks
Increasing `CONFIG_NODES_SHIFT` increases every embedded `nodemask_t`, which can affect stack usage and structure layout. A zero-node interpretation is not possible; `NODES_SHIFT == 0` still yields `MAX_NUMNODES == 1`, so non-NUMA builds behave as a single-node system.

## Test/Build Signals
Build coverage should include non-NUMA/default configurations and large-node configurations. Useful signals are successful compilation of headers embedding `nodemask_t`, no excessive frame-size warnings from stack nodemasks, and expected `MAX_NUMNODES` values in generated configuration-dependent code.
