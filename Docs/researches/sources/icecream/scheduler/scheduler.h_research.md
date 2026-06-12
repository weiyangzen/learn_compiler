# Research: sources/icecream/scheduler/scheduler.h

## Purpose
This header defines scheduler-level constants and the `SchedulerAlgorithmName` wrapper used to select among host-picking policies.

## Important APIs/Data Structures
- Preprocessor constants:
  - `DEBUG_SCHEDULER`
  - `STATS_UPDATE_WEIGHT`
- `class SchedulerAlgorithmName`
  - `enum Value`: `NONE`, `RANDOM`, `ROUND_ROBIN`, `LEAST_BUSY`, `FASTEST`, `UNDEFINED`
  - `to_string()`
  - conversion to `Value`
- Stream/string helpers:
  - `operator+=`
  - `operator<<`

## Control Flow
1. `scheduler.cpp` parses `-a/--algorithm` CLI input into a `SchedulerAlgorithmName`.
2. `pick_server()` switches over the enum and dispatches to the corresponding algorithm implementation.
3. Logging and startup messages use `to_string()` and `operator<<` to render the chosen algorithm.

## Dependencies
- Includes `../services/job.h` and `compileserver.h`, mostly so the scheduler implementation can include this header without reordering issues.
- Uses standard `iostream` and `string`.

## Integration Points
- Encapsulates the scheduler algorithm choice shared across CLI parsing, runtime selection, and logging.
- `STATS_UPDATE_WEIGHT` directly influences the `FASTEST` algorithm in `scheduler.cpp`.

## Risks
- `to_string()` returns `nullptr` in the fallback path, which should be unreachable but would be unsafe if ever hit.
- Policy constants here have cluster-wide behavioral consequences despite being simple compile-time values.

## Test/Build Signals
- Build signal is straightforward: scheduler compilation and CLI parsing depend on this header.
- Runtime validation should confirm that each named algorithm maps to the intended selection behavior and logging label.
