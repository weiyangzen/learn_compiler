# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/btf_map_in_map.c

## Purpose
Tests BTF-defined map-in-map behavior for array/hash outer maps, dynamic inner maps, and inner-map size compatibility.

## Important APIs/data structures
Uses `test_btf_map_in_map.skel.h`, `struct bpf_map`, `bpf_map__fd`, `bpf_map_get_info_by_fd`, map update/lookup syscalls, skeleton attach, and skeleton BSS input.

## Control flow
`test_btf_map_in_map()` runs lookup/update and different-size subtests. The lookup/update path loads and attaches the skeleton, updates outer maps with different inner map FDs, changes `skel->bss->input`, sleeps briefly for BPF execution, and verifies inner map values become input, input+1, or input+2. The size subtest checks socket-array size mismatch is rejected and validates array-of-maps behavior with a differently sized inner map.

## Dependencies
Depends on libbpf skeleton generation for `test_btf_map_in_map`, kernel support for BTF-defined maps, and map-in-map verifier behavior.

## Integration points
Connects BTF map declarations in BPF object code to user-space map creation and update semantics through skeleton APIs.

## Risks
Map-in-map validation depends on kernel support for BTF map metadata. The lookup/update subtest relies on the BPF program running after BSS input changes and short sleeps.

## Test/build signals
Pass signals are successful skeleton load/attach, map update success, exact inner map values after each input change, nonzero map IDs for selected inner maps, and expected success/failure for size-compatibility updates.
