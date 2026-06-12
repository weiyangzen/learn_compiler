# Research: sources/linux/tools/testing/selftests/bpf/cgroup_helpers.h

## Purpose
Declares cgroup helper APIs and logging macros for BPF selftests.

## Important APIs/data structures
Declares controller enabling, file writes, setup/join/remove helpers, xattr setting, cgroup id lookup, and net_cls classid helpers. Defines `clean_errno()` and `log_err()`.

## Control flow
Header only; functions are implemented in `cgroup_helpers.c`.

## Dependencies
Includes errno and string headers and expects stdio via users of `log_err`.

## Integration points
Shared public interface for tests that manipulate cgroup environments.

## Risks
Callers must respect relative path expectations and cleanup responsibilities.

## Test/build signals
Compile/link success and functioning cgroup setup in tests.
