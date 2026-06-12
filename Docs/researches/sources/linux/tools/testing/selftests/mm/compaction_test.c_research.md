# Research: sources/linux/tools/testing/selftests/mm/compaction_test.c

## Purpose
This test verifies that unevictable pages can be compacted sufficiently to allocate huge pages. It targets regressions in memory compaction for `MAP_LOCKED` pages.

## Important APIs/Data Structures
It uses `/proc/sys/vm/compact_unevictable_allowed`, `/proc/sys/vm/nr_hugepages`, `/proc/meminfo`, `mmap(MAP_LOCKED)`, `setrlimit(RLIMIT_MEMLOCK)`, and a linked `struct map_list` of locked mappings. `MAP_SIZE` is 100 MB.

## Control Flow
The test skips unless running as root and compaction of unevictable pages is allowed. It saves and sets huge pages to zero, raises memlock limits, reads free memory and huge page size, fragments about 80 percent of free memory with locked anonymous mappings filled with unique data, unmaps them, requests huge pages for about half the free memory, restores the initial huge page count, and passes if at least roughly one third of the tested memory could be allocated as huge pages.

## Dependencies
It depends on procfs/sysctl access, root, memory overcommit/availability, huge page support, and kselftest helpers.

## Integration Points
Built by the mm Makefile as `compaction_test`, it is part of the broader mm regression suite for huge page allocation and compaction behavior.

## Risks
The test consumes substantial memory and manipulates global huge page count. `read_memory_info()` shells out through `popen()` instead of parsing directly, so command availability/format matters. The map-list cleanup loop advances `entry` twice, which can leak list nodes and skip unmaps in the local process, though process exit reclaims memory.

## Test/Build Signals
Skip indicates prerequisites unsatisfied. Pass reports `check_compaction`; failure prints inability to allocate enough huge pages or sysctl/proc access errors.
