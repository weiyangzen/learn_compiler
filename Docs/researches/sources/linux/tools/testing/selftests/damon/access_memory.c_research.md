# Research: sources/linux/tools/testing/selftests/damon/access_memory.c

## Purpose
Creates synthetic memory access patterns for DAMON tests by allocating regions and touching them for a controlled time.

## Important APIs/Data Structures
Accepts number of regions, region size in bytes, access time in milliseconds, and optional repeat mode; uses malloc(), clock(), memset(), atoi(), and an access_mode enum.

## Control Flow
The program allocates an array of region pointers, allocates each region, then loops over regions and memset()s each until the requested per-region clock duration expires; repeat mode repeats forever.

## Dependencies
Requires libc allocation and timing; it is built as a TEST_GEN_FILE by the DAMON Makefile.

## Integration Points
Spawned by DAMON Python tests to provide predictable vaddr monitoring targets for quotas, WSS estimation, and apply interval checks.

## Risks
No allocation failure handling is present, and clock() measures CPU time rather than wall time. Repeat mode must be externally terminated by the test.

## Test/Build Signals
Usage errors return -1; otherwise the process exits after one pass or runs until killed in repeat mode.
