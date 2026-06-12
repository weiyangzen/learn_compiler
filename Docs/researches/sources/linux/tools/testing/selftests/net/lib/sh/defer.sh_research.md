# Research: sources/linux/tools/testing/selftests/net/lib/sh/defer.sh

## Purpose
`defer.sh` implements scoped, LIFO cleanup for Bash networking selftests. It lets tests register ordinary and priority cleanup commands and guarantees execution when a defer scope is popped.

## Important APIs/Data Structures
- Associative arrays `__DEFER__JOBS` and `__DEFER__NJOBS` store commands by `(scope_id, track, cleanup_id)`.
- `__DEFER__SCOPE_ID` tracks the current nesting level.
- Public functions include `defer_scope_push`, `defer_scope_pop`, `defer`, `defer_prio`, `defer_scopes_cleanup`, and `in_defer_scope`.
- `DEFER_PAUSE_ON_FAIL` optionally pauses when a cleanup command fails.

## Control Flow
`defer_scope_push` increments scope and clears counters. `defer` and `defer_prio` quote and store commands in default or priority tracks. `defer_scope_pop` runs priority cleanups in reverse order, then default cleanups in reverse order, wipes the scope, and decrements scope. `in_defer_scope` wraps a command between push and pop.

## Dependencies
It depends on Bash associative arrays, `eval`, and Bash's `${@@Q}` quoting. It is intended to be sourced by `lib.sh`.

## Integration Points
`lib.sh` sources this file and exposes higher-level `adf_*` helpers that schedule inverse operations. `tests_run` in `lib.sh` executes each test in a defer scope.

## Risks
Cleanup commands are executed through `eval`, so incorrect quoting by callers can be hazardous. `defer_scopes_cleanup` loops while scope is nonnegative, including scope zero. Failed cleanup commands do not change test status unless callers inspect output.

## Test/Build Signals
Runtime behavior is the only signal: resources registered by `defer` should be removed after `in_defer_scope` returns, with priority commands executed before default commands.
