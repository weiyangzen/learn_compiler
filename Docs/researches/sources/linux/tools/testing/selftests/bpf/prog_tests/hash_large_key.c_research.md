# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/hash_large_key.c

## Purpose
Tests BPF hash map behavior with a large composite key and BPF-side update/lookup interaction through the attached skeleton.

## Important APIs/Data Structures
Defines local `struct bigelement` with a 4096-byte array, uses `test_hash_large_key.skel.h`, map `hash_map`, `bpf_map_update_elem()`, and `bpf_map_lookup_elem()`.

## Control Flow
The test zeroes a large key, opens/loads and attaches the skeleton, inserts value 21 for the zero key, changes `key.c` to 1, performs a lookup, and expects value 42, indicating BPF-side logic populated or transformed the alternate key.

## Dependencies
Requires generated skeleton and kernel hash-map support for large keys.

## Integration Points
Exercises userspace map syscalls and BPF program behavior on a map with large key size.

## Risks
The expected value depends on the BPF program's attach trigger and map mutation logic. Large key layout must match exactly between userspace and BPF definition.

## Test/Build Signals
Passing signals are successful skeleton load/attach, successful update with the large key, successful lookup with modified key, and returned value equal to 42.
