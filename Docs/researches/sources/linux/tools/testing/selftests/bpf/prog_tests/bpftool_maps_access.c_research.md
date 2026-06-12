# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/bpftool_maps_access.c

## Purpose

This file tests bpftool map access behavior against protected and unprotected BPF maps, both by name and by pinned path. It also tests bpftool creation and update of nested map-in-map objects and basic BTF listing.

## Important APIs/data structures

- Skeleton: `security_bpf_map`, which supplies protected and unprotected maps plus security programs controlling write/delete access.
- `enum map_protection` and `struct test_desc` describe each access scenario: map protection, pinning, pin path, and whether writes must fail.
- bpftool helper APIs: `run_bpftool_command()` and command buffer size `MAX_BPFTOOL_CMD_LEN`.
- Command helpers build bpftool operations for map lookup, BTF dump, update, delete, iterator pin/read, map create, and map-in-map update.
- Constants define map names, bpffs pin directory, iterator object `bpf_iter_map_elem.bpf.o`, and nested map names.

## Control flow

`test_bpftool_maps_access()` calls `general_setup()` to load and attach the security skeleton, initialize protected and unprotected maps, enable protection in `prot_status_map`, and create `/sys/fs/bpf/test_bpftool_map`. For each test descriptor, `test_setup()` fills in skeleton map pointers and optionally pins the map, then `test_basic_access()` builds either a `name <map>` or `pinned <path>` handle. It runs bpftool lookup and BTF dump expecting success, then update and delete expecting success or failure according to `write_must_fail`. If delete succeeds, it restores the value. It also pins a map iterator and reads it with `cat`.

The `nested_maps` subtest creates an inner array map and an outer `hash_of_maps`, adds two valid entries by inner map name, and expects a third entry to fail due to the outer map limit. The `btf_list` subtest runs `bpftool btf list`.

## Dependencies

The file depends on bpftool helper infrastructure, `test_progs.h`, `security_bpf_map.skel.h`, bpffs at `/sys/fs/bpf`, `bpf_iter_map_elem.bpf.o`, and permissions for BPF LSM/security hooks and bpftool map operations.

## Integration points

The exported entrypoint is `test_bpftool_maps_access()`. It integrates a BPF security program with external bpftool commands, validating that bpftool respects map access policy through both names and pinned paths. It also uses bpftool's iterator pinning path as an integration point with BPF iterators.

## Risks

The test creates and removes a fixed bpffs directory and fixed map names, so concurrent runs can conflict. `test_cleanup()` unpins with a null path through libbpf's map object state, which depends on successful pin setup. The command helper for `cat` formats into a buffer smaller than the declared command buffer, so very long iterator paths would be risky, though the fixed path is short. Assertions around write/delete invert return codes based on `write_must_fail`, making command convention changes visible.

## Test/build signals

Build success requires the security skeleton and bpftool helper headers. Runtime success requires setup attachment, successful read/BTF operations for all maps, write/delete failures only for protected maps, successful iterator pin/read, nested map creation/update behavior, `btf list` success, and cleanup of pinned maps/directories.
