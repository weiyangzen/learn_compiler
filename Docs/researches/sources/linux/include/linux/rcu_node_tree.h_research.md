# Research: sources/linux/include/linux/rcu_node_tree.h

## Purpose
This header computes the compile-time shape of the RCU combining-node hierarchy from CPU count and fanout configuration.

## Important APIs/data structures
Macros define `RCU_FANOUT`, `RCU_FANOUT_LEAF`, fanout capacity per level, `RCU_NUM_LVLS`, per-level node counts, total `NUM_RCU_NODES`, and initializer lists for level counts and node names. The maximum supported hierarchy here is four levels.

## Control flow
Preprocessor conditionals compare `NR_CPUS` against fanout capacities. They select a one-, two-, three-, or four-level hierarchy, or emit a compile-time error if configured fanout cannot cover `NR_CPUS`.

## Dependencies
It includes `linux/math.h` for `DIV_ROUND_UP`. It depends on `NR_CPUS`, `CONFIG_RCU_FANOUT`, `CONFIG_RCU_FANOUT_LEAF`, and `CONFIG_64BIT`.

## Integration points
Tree RCU and Tree SRCU structure sizing use these definitions. The header is available beyond private RCU internals because SRCU structure size depends on these constants.

## Risks
Misconfigured fanout causes a build error. Large CPU-count systems are sensitive to these values because they determine contention points, memory footprint, and initialization array sizes.

## Test/build signals
Signals include builds across CPU-count configurations, explicit fanout overrides, 32-bit and 64-bit defaults, and verification that RCU node arrays and name initializers have matching lengths.
