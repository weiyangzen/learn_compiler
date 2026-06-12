# Research: sources/linux/tools/perf/util/target.c

## Purpose
Implements target option validation, UID parsing, and target-specific error formatting for perf commands.

## Important APIs/data structures
Implements `target__validate`, `parse_uid`, and `target__strerror`. It uses `struct target`, `enum target_errno`, and the local `target__error_str` table whose ordering must match the enum.

## Control flow
`target__validate` normalizes `pid` into `tid`, then resolves mutually exclusive options by clearing lower-priority fields and returning the first override warning/error: PID/TID over CPU/system, BPF over CPU/PID/thread, and system/CPU over per-thread. `parse_uid` first tries `getpwnam_r`, then parses a numeric UID and validates it with `getpwuid_r`. `target__strerror` delegates nonnegative errnos to `str_error_r` and formats perf target override errors for negative target errno values.

## Dependencies
Depends on `target.h`, password database APIs, stdio/stdlib/string, Linux kernel/string helpers, and `str_error_r`.

## Integration points
Used by perf command option parsing before building evlists, thread maps, CPU maps, or BPF targets. Its return code tells callers which user-facing override message to display.

## Risks
Validation mutates the `struct target` in place, so callers should not expect original conflicting options to remain available. `parse_uid` returns `UINT_MAX` as a sentinel even though `uid_t` may vary by platform. The error string table must stay synchronized with `enum target_errno`.

## Test/build signals
Tests should cover each option conflict, in-place field clearing, first-error precedence, user-name and numeric UID parsing, invalid UID strings, and `target__strerror` for system errnos and target errnos.
