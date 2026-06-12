# Research: sources/linux/tools/perf/util/rlimit.h

## Purpose
`rlimit.h` declares perf resource-limit helpers and the small state enum used when progressively raising the open-file limit.

## Important APIs/data structures
`enum rlimit_action` has `NO_CHANGE`, `SET_TO_MAX`, and `INCREASED_MAX`. The header declares `rlimit__bump_memlock` and `rlimit__increase_nofile`.

## Control flow
Callers keep an `enum rlimit_action` variable and pass it to `rlimit__increase_nofile` when fd creation hits limits. The helper advances the state on success. Memlock bumping is a one-shot best-effort call.

## Dependencies
The header uses `bool` but does not include `stdbool.h` itself in this file, so includers must already provide it or rely on existing include order. Implementation uses system rlimit APIs.

## Integration points
The helpers are used by perf subsystems that create BPF maps or many perf_event fds.

## Risks
The include contract for `bool` is implicit. The nofile action enum is mutable state and should not be shared across unrelated retry loops unless that is intended.

## Test/build signals
Build coverage should catch missing `bool` includes in new users. Runtime tests should verify action-state advancement and fallback behavior.
