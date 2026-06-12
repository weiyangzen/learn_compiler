# Research: sources/linux/tools/testing/memblock/lib/slab.c

## Purpose
Provides minimal slab allocator state for the memblock simulator.

## Important APIs/data structures
Defines global `enum slab_state slab_state` and function `slab_is_available()`, returning whether `slab_state >= UP`.

## Control flow
No complex flow; availability is a direct comparison.

## Dependencies
Includes `<linux/slab.h>` for `enum slab_state` and `UP`.

## Integration points
Satisfies slab availability references from kernel memory-management code compiled into the simulator.

## Risks
The simulator does not model real slab allocation state transitions here; tests that need actual slab behavior require other shims or will be out of scope.

## Test/build signals
Successful memblock simulator link confirms the symbol is available; behavior is indirectly exercised if memblock code checks `slab_is_available()`.
