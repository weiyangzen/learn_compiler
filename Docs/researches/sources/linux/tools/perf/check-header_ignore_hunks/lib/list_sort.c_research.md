# Research: sources/linux/tools/perf/check-header_ignore_hunks/lib/list_sort.c

## Purpose

This file is not compiled source; it is an ignore-hunk pattern file for `tools/perf/check-headers.sh`. It records an intentional difference between `tools/lib/list_sort.c` and the kernel's `lib/list_sort.c` so header/source synchronization checks can ignore that hunk.

## Important APIs/Data Structures

- The content is a unified diff hunk, not C code for the build.
- It introduces the ignored addition of `u8 count = 0;` and a callback block in a merge loop that periodically calls `cmp(priv, b, b)` when `count` wraps.
- The ignored code relates to `struct list_head` merge-sort internals and the client comparator callback.

## Control Flow

`check-headers.sh` runs `diff -u` between the tools copy and the kernel copy, then pipes the diff through `grep -vf` using this file. Matching lines are filtered out before the script checks that no differences remain. This file therefore controls check-time behavior only.

## Dependencies

- Consumed by `check_ignore_some_hunks lib/list_sort.c` in `check-headers.sh`.
- Depends on the diff output text staying stable enough for `grep -vf` pattern matching.
- Conceptually tied to `tools/lib/list_sort.c` and `lib/list_sort.c`.

## Integration Points

- Allows perf to carry a known divergence in the copied list sort implementation while still warning on other drift.
- The ignored hunk exists because the tools copy may need comparator callbacks during long unbalanced merges, for example to let a comparator call `cond_resched()` periodically.

## Risks

- Because the file is used as grep patterns, overly broad lines can hide unrelated differences.
- If upstream diff context changes, the ignore patterns may stop matching and `check-headers.sh` will warn again.
- Treating this as compilable C would be incorrect; it is only check metadata.

## Test/Build Signals

- `tools/perf/check-headers.sh` should not warn solely because of this known `lib/list_sort.c` hunk.
- Removing or narrowing the patterns can surface the intentional tools/kernel difference.
- Expanding the patterns should be reviewed carefully because it can mask real synchronization drift.
