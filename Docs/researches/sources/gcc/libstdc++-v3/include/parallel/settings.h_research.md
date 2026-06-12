# Research: sources/gcc/libstdc++-v3/include/parallel/settings.h

## Purpose
This file defines the run-time configuration object for GNU parallel mode, including algorithm selection, threshold heuristics, and hardware-tuning estimates.

## Important APIs/Data Structures
- Macro `_GLIBCXX_PARALLEL_CONDITION(__c)`: central gate deciding whether to execute a parallel algorithm.
- Struct `_Settings` with:
  - global strategy enums (`algorithm_strategy`, `sort_algorithm`, `partial_sum_algorithm`, etc.)
  - per-algorithm minimal-size thresholds
  - algorithm-specific tuning fields
  - hardware-estimate fields (`L1_cache_size`, `L2_cache_size`, `TLB_size`, `cache_line_size`)
  - statistics field `qsb_steals`
- Static methods:
  - `get()`
  - `set(_Settings&)`

## Control Flow
There is little direct executable logic here:
1. `_GLIBCXX_PARALLEL_CONDITION` checks whether the global strategy forces sequential or parallel execution.
2. `_Settings` default-construction seeds all heuristics and thresholds.
3. Other headers call `get()` to branch on these values during algorithm dispatch.

## Dependencies
- `parallel/types.h` for enums and basic integer types.
- OpenMP thread-count access is referenced indirectly through the condition macro.

## Integration Points
- This is the main run-time policy hub for the entire parallel subsystem.
- Files such as `partial_sum.h`, `partition.h`, `random_shuffle.h`, `sort.h`, and `workstealing.h` all read fields from `_Settings`.
- User code can affect behavior globally through `set(...)`.

## Risks
- Because settings are global, behavior is process-wide rather than algorithm-instance-local.
- Several defaults are heuristic and hardware-sensitive; stale defaults can hurt performance on modern systems.
- The condition macro encodes policy in preprocessor form, which makes debugging and instrumentation harder than a normal function.

## Test/Build Signals
- The default constructor effectively documents expected threshold values and algorithm defaults.
- Unit tests should validate `force_sequential`, `force_parallel`, and `heuristic` strategy outcomes.
- Integration tests should verify that each consuming algorithm honors its corresponding minimal-size and tuning fields.
