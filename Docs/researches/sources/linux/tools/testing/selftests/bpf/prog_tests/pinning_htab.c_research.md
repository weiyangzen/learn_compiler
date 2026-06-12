# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/pinning_htab.c

## Purpose
This test validates explicit pin and unpin operations for pinned hash maps that contain timer values, covering both preallocated and non-preallocated variants.

## Important APIs/data structures
- `unpin_map()` loads `test_pinning_htab`, finds a map by name, pins it to a supplied path, and unpins it.
- `test_pinning_htab()` creates subtests for `timer_prealloc` and `timer_no_prealloc`.
- Uses `bpf_object__find_map_by_name()`, `bpf_map__pin()`, and `bpf_map__unpin()`.

## Control flow
For each subtest, the helper opens and loads the skeleton, locates the target map, pins it under `/sys/fs/bpf`, unpins it, and destroys the skeleton.

## Dependencies
Requires bpffs access and the generated `test_pinning_htab` skeleton with maps named `timer_prealloc` and `timer_no_prealloc`.

## Integration points
The test is a libbpf map API smoke test for BPF maps with timer-containing values, integrated through selftest subtest names.

## Risks
Fixed pin paths can collide with stale files. The test only verifies API success, not timer behavior after pinning.

## Test/build signals
Pass requires skeleton load, map lookup, successful pin, and successful unpin for both map variants.
