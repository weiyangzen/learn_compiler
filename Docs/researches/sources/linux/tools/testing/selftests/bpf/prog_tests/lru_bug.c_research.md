# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/lru_bug.c

## Purpose
Regression test for an LRU map bug where preallocated LRU pop must call value initialization/check logic. It ensures the BPF program observes a clean initialized value path.

## Important APIs/data structures
Uses `lru_bug.skel.h`, `lru_bug__open_and_load()`, `lru_bug__attach()`, and the data field `result` exported by the BPF object.

## Control flow
The test opens and loads the skeleton, attaches it, sleeps briefly to allow the program to run, then asserts `skel->data->result` is zero. Cleanup destroys the skeleton.

## Dependencies
Depends on the BPF-side LRU map program and whatever attach point the skeleton defines. Uses `test_progs.h` assertions.

## Integration points
This is a narrowly scoped map implementation regression test integrated as `test_lru_bug()` in the selftest runner.

## Risks
The `usleep(1)` trigger window assumes the attach point is exercised quickly enough. The test result is a single BPF-side integer, so failures require inspecting the companion BPF program for detail.

## Test/build signals
A pass is successful skeleton load/attach and `result == 0`, meaning the preallocated LRU pop path behaved as expected.
