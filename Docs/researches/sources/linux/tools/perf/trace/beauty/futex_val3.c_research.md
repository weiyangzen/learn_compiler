# Research: sources/linux/tools/perf/trace/beauty/futex_val3.c

## Purpose
This file formats the futex `val3` argument when it represents a bitset, especially the common `FUTEX_BITSET_MATCH_ANY` value.

## Important APIs/data structures
It provides a fallback definition for `FUTEX_BITSET_MATCH_ANY` and defines `syscall_arg__scnprintf_futex_val3()`, aliased as `SCA_FUTEX_VAL3`.

## Control flow
The formatter reads `arg->val` as an unsigned bitset. If it equals `FUTEX_BITSET_MATCH_ANY`, it prints `MATCH_ANY` with optional `FUTEX_BITSET_` prefix. Otherwise it prints the numeric bitset value in hex-like format.

## Dependencies
It depends on `<linux/futex.h>` and surrounding perf trace beauty context for `struct syscall_arg` and `scnprintf()`.

## Integration points
`SCA_FUTEX_VAL3` complements `SCA_FUTEX_OP` in futex syscall argument formatting, making `val3` readable for bitset-based futex operations.

## Risks
Only one symbolic bitset value is recognized. Other meaningful bit patterns are printed numerically. The numeric format string is `%#xd`, which prints a hex-prefixed number followed by `d`, matching the source but potentially surprising in output.

## Test/build signals
Build success confirms futex definitions are available. Runtime validation is `FUTEX_BITSET_MATCH_ANY` or `MATCH_ANY` output for `0xffffffff`.
