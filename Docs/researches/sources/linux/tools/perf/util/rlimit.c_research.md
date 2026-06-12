# Research: sources/linux/tools/perf/util/rlimit.c

## Purpose
`rlimit.c` provides helper functions for increasing process resource limits used by perf, especially memlock for BPF maps and nofile for large event fd sets.

## Important APIs/data structures
Public functions are `rlimit__bump_memlock` and `rlimit__increase_nofile`. The latter updates an `enum rlimit_action` state machine declared in `rlimit.h`.

## Control flow
`rlimit__bump_memlock` reads `RLIMIT_MEMLOCK`, tries to quadruple current and max limits, falls back to doubling if the first `setrlimit` fails, and logs debug information if both attempts fail. `rlimit__increase_nofile` preserves `errno`, then either sets current `RLIMIT_NOFILE` to max or increases max/current by 1000 depending on the action state. On success it advances the state and restores the original errno.

## Dependencies
The file uses POSIX `getrlimit`/`setrlimit`, `sys/resource.h`, `sys/time.h`, errno preservation, and perf debug logging.

## Integration points
Perf tracing, BPF, and recording paths can call these helpers before creating many fds or BPF maps. The nofile helper is designed for repeated attempts, moving through `NO_CHANGE`, `SET_TO_MAX`, and `INCREASED_MAX`.

## Risks
Limit changes may fail due to privileges, hard-limit policy, or container restrictions. Multiplying `rlim_t` values can overflow on unusual limits. `rlimit__bump_memlock` only logs failures, so callers may proceed and fail later.

## Test/build signals
Tests should cover successful limit reads, failure-preserving errno behavior, state transitions in `rlimit__increase_nofile`, and behavior under restricted user limits.
