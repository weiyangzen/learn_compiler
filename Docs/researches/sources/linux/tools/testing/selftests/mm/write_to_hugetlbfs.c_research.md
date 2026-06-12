# Research: sources/linux/tools/testing/selftests/mm/write_to_hugetlbfs.c

## Purpose
`write_to_hugetlbfs.c` allocates hugetlb memory through hugetlbfs files, anonymous `MAP_HUGETLB`, or System V shared memory, optionally populates and writes it, and can hold the allocation until interrupted.

## Important APIs/Data Structures
- `enum method` selects `HUGETLBFS`, `MMAP_MAP_HUGETLB`, or `SHM`.
- CLI options include path, size, method, populate, write, sleep, private mapping, and no-reserve.
- Global `shmaddr` and `shmid` let the SIGINT handler detach and remove SHM allocations.

## Control Flow
- `main()` parses options, validates path, size, method, and flags, then allocates using the selected method.
- Hugetlbfs mode opens the target path and maps it shared/private with optional `MAP_POPULATE` and `MAP_NORESERVE`.
- MAP_HUGETLB mode maps anonymous hugetlb memory.
- SHM mode creates and attaches a `SHM_HUGETLB` segment, trying a second key if the first fails.
- Optional write mode fills memory with byte value 1. Optional sleep mode prints `DONE` and holds memory until a signal.

## Dependencies
- Uses libc, `mmap()`, hugetlbfs, `MAP_HUGETLB`, SysV SHM, signal handling, and filesystem permissions.
- The shell wrapper may place it in a memory cgroup before execution.

## Integration Points
- Designed for hugetlb reservation/charging selftests that need precise allocation method, reservation, and lifetime control.
- Sleep mode provides a synchronization point for parent scripts that need the mapping to remain charged.

## Risks
- `strncpy()` truncates long paths silently within a 256-byte buffer.
- SHM cleanup only happens on SIGINT through the custom handler; other termination paths may leave segments until normal IPC cleanup mechanisms.
- Private/no-reserve/populate combinations expose kernel-specific overcommit and reservation behavior and may fail depending on pool state.

## Test/Build Signals
- Prints allocation method, mapping mode, reserve mode, returned address for `MAP_HUGETLB`, SHM ids, and `DONE` in hold mode.
- Exits nonzero through `err()` or explicit failure paths when allocation or mapping fails.
