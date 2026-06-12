# Research: sources/linux/kernel/sched/cpudeadline.h

## Purpose
`cpudeadline.h` declares the CPU deadline tracking structure and APIs used by the deadline scheduler class. It is the local scheduler header contract for maintaining a root-domain max-heap of CPU deadlines.

## Important APIs/Data Structures
- `IDX_INVALID` is the sentinel for CPUs not present in the heap.
- `struct cpudl_item` stores `dl`, `cpu`, and `idx`.
- `struct cpudl` stores the heap lock, heap size, free CPU mask, and item array.
- Declared APIs are `cpudl_find()`, `cpudl_set()`, `cpudl_clear()`, `cpudl_init()`, and `cpudl_cleanup()`.

## Control Flow
This header has no executable control flow. It defines the state layout that `cpudeadline.c` mutates and that root-domain initialization/cleanup and deadline balancing call through the declared functions.

## Dependencies
The header depends on Linux type definitions, raw spinlocks, cpumasks, and `struct task_struct` declarations from included scheduler headers. Consumers need SCHED_DEADLINE semantics for interpreting the `dl` field.

## Integration Points
- Included by scheduler internals that own `struct root_domain::cpudl`.
- Used by `deadline.c` to publish each runqueue's earliest deadline and to search for later-deadline CPUs.
- Paired directly with `cpudeadline.c`, which owns all function implementations.

## Risks
Because `struct cpudl_item::idx` is both public within scheduler internals and used as heap metadata, any external mutation would corrupt heap invariants. The `free_cpus` mask must be allocated before use and freed during root-domain cleanup. The header exposes raw structure fields rather than opaque accessors, so future layout changes require auditing all scheduler users.

## Test/Build Signals
Compilation of `deadline.c` and root-domain setup is the primary build signal. Runtime validation comes from the `cpudeadline.c` behaviors: successful initialization, correct CPU selection, and clean teardown under scheduler domain rebuild and CPU hotplug.
