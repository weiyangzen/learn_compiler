# Research: sources/linux/include/linux/parman.h

## Purpose
Declares a priority-array manager used to maintain ordered items in a linear indexed area while allowing backend resize and move operations.

## Important APIs/Data Structures
`enum parman_algo_type` currently exposes `PARMAN_ALGO_TYPE_LSORT`. `struct parman_item` holds list linkage and assigned index. `struct parman_prio` groups items by priority. `struct parman_ops` describes backend capacity, resize step, resize callback, move callback, and algorithm. Public APIs create/destroy a manager, initialize/finalize priorities, and add/remove items.

## Control Flow
Callers create a `struct parman` with operations and private data, initialize priority buckets, then add/remove items. The implementation can call `resize()` to grow/shrink the linear area and `move()` to relocate existing ranges while preserving priority ordering.

## Dependencies
Includes `linux/list.h` for intrusive list structures. The opaque `struct parman` implementation is external.

## Integration Points
Drivers or subsystems with hardware tables indexed by priority can use this manager to coordinate table compaction and movement while delegating actual hardware updates through callbacks.

## Risks
Callback implementations must correctly handle overlapping moves and failed resizes. Item and priority lifetimes are caller-managed; finalizing a priority with live items would violate the expected ownership model.

## Test/Build Signals
Build coverage checks callback type compatibility. Runtime tests should exercise insert/remove ordering, resize thresholds, move callback sequences, and failure handling from `resize()`.
