# Research: sources/linux/tools/testing/selftests/bpf/sysctl_helpers.c

## Purpose
This C helper implements small utilities for selftests that need to change sysctl files and optionally preserve the previous value.

## Important APIs/Data Structures
It exports `sysctl_set` and `sysctl_set_or_fail`. Both operate on filesystem paths and string values. `sysctl_set_or_fail` uses `PRINT_FAIL` from `test_progs.h`.

## Control Flow
`sysctl_set` opens the sysctl path read-write, optionally scans the old value into `old_val`, compares it with `new_val`, seeks back to the start, writes the new value when needed, closes the file, and returns zero or a negative errno. `sysctl_set_or_fail` wraps it and prints a formatted failure message when the return value is nonzero.

## Dependencies
It depends on libc file I/O, `errno`, `string.h`, `sysctl_helpers.h`, and `test_progs.h`.

## Integration Points
Selftest code can call these helpers before/after BPF tests that require kernel sysctl toggles, using `old_val` to restore state later.

## Risks
The helper reads and writes whitespace-delimited string values only. It does not truncate files explicitly after writing shorter values, relying on sysctl file semantics. Callers must provide a sufficiently large `old_val` buffer.

## Test/Build Signals
Build signal is successful linkage into selftest binaries. Runtime signal is zero return after setting a writable sysctl, or negative errno plus `PRINT_FAIL` output from the `_or_fail` wrapper.
