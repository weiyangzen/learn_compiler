# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_map_ptr.c

## Purpose
This fixture tests direct verifier access to `map_ptr` objects. It verifies which fields of a `struct bpf_map` may be read, rejects writes and negative offsets, and checks that zero-valued pointer arithmetic around map pointers remains acceptable only for privileged verifier paths where supported.

## Important APIs/Data Structures
The file declares an array map `map_array_48b` with `struct test_val` values and a hash map `map_hash_16b` with `struct other_val` values. It uses naked socket programs, `bpf_map_lookup_elem`, direct loads from map pointer addresses, `BPF_F_ANY_ALIGNMENT`, and privileged/unprivileged annotations.

## Control Flow
The first tests form a `map_ptr` immediate and read from negative or non-field offsets, or attempt to write through the map pointer. The accepted `ops`-field test reads from offset zero. The final two cases add zero to a map pointer before calling `bpf_map_lookup_elem`, with both `map_ptr + r` and `r + map_ptr` ordering.

## Dependencies
The expected behavior depends on verifier map-pointer access policy, the modeled `struct bpf_map` layout, privilege checks for direct map pointer access, and helper argument typing for `bpf_map_lookup_elem`.

## Integration Points
This source is a converted verifier test that integrates through libbpf map declarations and verifier log annotations. It does not require real map contents; the verifier validates pointer classes during load.

## Risks
`struct bpf_map` layout comments are tied to kernel internals, including the field boundary around offset 33. Layout changes or permission-policy changes can require expected-message updates. Unprivileged outcomes intentionally differ from privileged outcomes.

## Test/Build Signals
Failure signals include invalid negative access, `only read from bpf_array is supported`, non-existent field diagnostics, and unprivileged privilege errors. Success signals include reading the allowed field and zero-offset map-pointer arithmetic paths returning zero.
