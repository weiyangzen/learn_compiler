# Research: sources/linux/tools/testing/selftests/bpf/progs/arena_strsearch.c

## Purpose
Runs an in-BPF glob/string-search selftest using arena-resident constant test data and arena string helpers.

## Important APIs/Data Structures
Defines a `BPF_MAP_TYPE_ARENA`, includes `bpf_arena_strsearch.h`, declares `struct glob_test`, helper `test()`, packed arena string table `glob_tests`, and global `skip`.

## Control Flow
`arena_strsearch()` iterates the packed test table, reading expected result, pattern, and string with `bpf_arena_strlen`, calls `glob_match`, counts successes, and returns zero if all cases pass or `-1` if any fail.

## Dependencies
Depends on `vmlinux.h`, `bpf_experimental.h`, the arena map, and `bpf_arena_strsearch.h`.

## Integration Points
Integrates reusable arena string/glob helpers with a syscall BPF program and compact `.init.rodata`-style test data.

## Risks
The packed string format is easy to break because offsets are implicit. Bounded-loop and string-helper verifier behavior must permit the iteration.

## Test/Build Signals
Success is a zero return from `arena_strsearch()` after all embedded glob cases match their expected results.
