# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/test_mmap_inner_array.c

## Purpose
This test validates mmap access to an inner array map and interaction with an outer map that selects the inner map by current PID.

## Important APIs/data structures
It uses `mmap_inner_array` skeleton maps `inner_array` and `outer_map`. The test mmaps the inner map fd, treats the mapping as `__u64 *`, and checks BSS flags `pid_match`, `outer_map_match`, and `done` plus skeleton data field `match_value`.

## Control flow
`test_mmap_inner_array()` opens/loads the skeleton, mmaps the inner array map for shared read/write access, attaches the BPF program, sets `bss->pid`, waits briefly, and asserts that only PID matching happened. It then updates `outer_map` with the PID key and inner array fd value, waits again, and asserts that the BPF side found the outer-map entry and wrote the expected value through the mmapped inner map.

## Dependencies
Dependencies include `mmap_inner_array.skel.h`, map mmap support, `sysconf(_SC_PAGE_SIZE)`, and libbpf map update APIs.

## Integration points
It tests BPF map-in-map lookup with userspace mmap visibility, crossing BPF program state, map fd updates, and direct userspace map memory observation.

## Risks
Timing relies on `usleep(1)` to allow the attached program to run. Missing mmap support for the map type or map-in-map update issues would fail early.

## Test/build signals
Pass signals are successful mmap, attach, outer map update, and exact transitions from no match/value zero to match/done/value `match_value`.
