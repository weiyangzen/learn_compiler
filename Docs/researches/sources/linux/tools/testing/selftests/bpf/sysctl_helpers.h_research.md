# Research: sources/linux/tools/testing/selftests/bpf/sysctl_helpers.h

## Purpose
This header declares sysctl helper functions used by BPF selftest userspace code.

## Important APIs/Data Structures
It declares `int sysctl_set(const char *sysctl_path, char *old_val, const char *new_val);` and `int sysctl_set_or_fail(const char *sysctl_path, char *old_val, const char *new_val);`.

## Control Flow
There is no runtime control flow in the header. Include guards prevent duplicate declarations.

## Dependencies
It has no external includes; implementation dependencies live in `sysctl_helpers.c`.

## Integration Points
Selftest C files include this header when they need to set a sysctl and optionally log failures through the test framework.

## Risks
The API does not encode buffer length for `old_val`, so callers must size it safely. It also assumes string-form sysctl values.

## Test/Build Signals
Build success means declarations match the implementation and callers link against `sysctl_helpers.c`.
