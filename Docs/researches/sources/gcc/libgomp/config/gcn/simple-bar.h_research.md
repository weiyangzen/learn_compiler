# Research: sources/gcc/libgomp/config/gcn/simple-bar.h

## Purpose
This header defines a simplified barrier abstraction for GCN thread-pool coordination, backed directly by hardware workgroup barriers.

## Important APIs/Data Structures
`gomp_simple_barrier_t` is an `int` placeholder, and the API is `gomp_simple_barrier_init`, `gomp_simple_barrier_destroy`, `gomp_simple_barrier_wait`, and `gomp_simple_barrier_wait_last`.

## Control Flow
Initialization and destruction are no-ops because hardware state is implicit. Both wait functions emit `s_barrier`; the "last" variant cannot optimize away waiting because the hardware barrier has no signal-only mode.

## Dependencies
It depends on GCN ISA support for `s_barrier`.

## Integration Points
GCN thread-pool startup and wakeup code in `team.c` uses this simpler barrier rather than the full task-aware barrier API.

## Risks
Because the type carries no state, the implementation assumes fixed workgroup participation and cannot express partial or dynamically sized participant sets beyond what hardware already defines.

## Test/Build Signals
Signals include clean synchronization of prestarted worker threads in GCN team startup/shutdown paths.
