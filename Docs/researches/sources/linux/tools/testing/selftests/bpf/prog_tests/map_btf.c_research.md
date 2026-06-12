# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/map_btf.c

## Purpose
Tests map BTF lifetime handling for normal maps and map-in-map inner maps when programs and maps are freed asynchronously. It tries to expose use-after-free or refcount bugs around map BTF.

## Important APIs/data structures
Uses `normal_map_btf.skel.h`, `map_in_map_btf.skel.h`, `bpf_map_create`, `dup`, `bpf_map__delete_elem`, `kern_sync_rcu()`, and BSS flag `done`.

## Control flow
`do_test_normal_map_btf()` loads/attaches a skeleton, waits for BPF-side completion, creates many percpu arrays to slow deferred free, duplicates the tested array fd, destroys the skeleton, waits for RCU plus delay, closes the extra maps, then closes the duplicate. `do_test_map_in_map_btf()` duplicates an inner map fd, deletes it from the outer map, destroys the skeleton, waits, and closes the duplicate.

## Dependencies
Requires generated skeletons, BTF-enabled map definitions, RCU sync helper, and map creation support.

## Integration points
Targets kernel map/BTF refcounting paths hit during program/map teardown and map-in-map inner map removal.

## Risks
Uses `usleep()` delays to increase the chance of deferred-free ordering; timing can be nondeterministic. Some auxiliary map allocations may fail and are tolerated.

## Test/build signals
Passing signals are successful skeleton load/attach, BSS `done == true`, successful inner-map deletion, and no crash or assertion failure through deferred cleanup.
