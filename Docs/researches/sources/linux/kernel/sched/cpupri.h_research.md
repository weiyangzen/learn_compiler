# Research: sources/linux/kernel/sched/cpupri.h

## Purpose
`cpupri.h` declares the priority-bucket data structures and API used by real-time scheduler balancing. It is the local contract for tracking each CPU's current highest scheduling priority inside a root domain.

## Important APIs/Data Structures
- `CPUPRI_NR_PRIORITIES` is `MAX_RT_PRIO + 1`, covering normal, RT1-RT99, and higher-than-RT classes.
- `CPUPRI_INVALID`, `CPUPRI_NORMAL`, and `CPUPRI_HIGHER` define non-RT sentinel buckets.
- `struct cpupri_vec` stores an atomic CPU count and a mask for one priority bucket.
- `struct cpupri` stores all priority vectors and a `cpu_to_pri` reverse map.
- Declared APIs are `cpupri_find()`, `cpupri_find_fitness()`, `cpupri_set()`, `cpupri_init()`, and `cpupri_cleanup()`.

## Control Flow
This header contains no executable logic. It describes the state that `cpupri.c` maintains and the functions used by scheduler classes to initialize, query, update, and destroy CPU priority maps.

## Dependencies
The header depends on atomics, cpumasks, and RT scheduler priority definitions. Function declarations reference `struct task_struct`, provided by scheduler users including `sched.h`.

## Integration Points
- Embedded in root-domain scheduler state and used by RT and deadline classes.
- `deadline.c` uses `cpupri_set()` alongside cpudl updates when deadline tasks enter or leave a CPU.
- `rt.c` and related balancing code use the find APIs to locate CPUs with lower-priority work.

## Risks
The structure fields are visible to scheduler internals, so external code could bypass the ordering guarantees implemented in `cpupri_set()`. Priority constants must stay aligned with `convert_prio()` in `cpupri.c` and Linux RT priority numbering. The mask pointers must be initialized before any lookup and freed only after root-domain users are gone.

## Test/Build Signals
Compilation of RT/deadline scheduler classes is the primary build signal. Runtime validation comes from `cpupri.c`: successful initialization, correct priority bucket membership, stable RT migration decisions, and clean root-domain teardown during sched-domain rebuilds.
