# Research: sources/linux/tools/testing/selftests/mm/map_populate.c

## Purpose
This test checks that `MAP_POPULATE | MAP_PRIVATE` preserves copy-on-write semantics for a file mapping. A populated private child mapping must not observe later writes through a shared mapping of the same file.

## Important APIs/data structures
The file uses `tmpfile()`, `ftruncate()`, shared and private `mmap()`, `msync()`, `socketpair()`, `fork()`, and kselftest counters. `BUG_ON()` centralizes fatal checks. `MMAP_SZ` is one 4 KiB mapping and `TESTS_IN_CHILD` is the expected child result count.

## Control flow
`main()` creates a temporary file, maps it shared, writes `0xdeadbabe`, and forks. The child maps the file `MAP_PRIVATE | MAP_POPULATE`, verifies the original value, then waits. The parent changes the shared mapping to `0x22222BAD`, syncs, releases the child, and transfers the child's pass/fail count back into the parent kselftest counters.

## Dependencies
It depends on a filesystem that supports `ftruncate()` on `tmpfile()` and on normal fork/socketpair IPC. It includes `vm_util.h` only for the filesystem skip helper path.

## Integration points
The test is a standalone mm selftest with child-side assertions. It manually bridges kselftest pass/fail accounting from the child process into the parent because kselftest counters are process-local.

## Risks
Child result propagation relies on exit status and only has two test results. Filesystems with unusual tmpfile behavior may skip or fail early. The code assumes `unsigned long` is suitable for the stored test words.

## Test/build signals
The plan contains two results from the child: the private mapping must not equal the parent's later shared value and must still equal `0xdeadbabe`.
