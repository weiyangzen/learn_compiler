# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/global_data_init.c

## Purpose
Tests libbpf's ability to override initial values for an internal `.rodata` global-data map before object load and reject overrides after load.

## Important APIs/Data Structures
Uses `bpf_object__open_file()`, `bpf_object__find_map_by_name()`, `bpf_map__is_internal()`, `bpf_map__value_size()`, `bpf_map__set_initial_value()`, `bpf_object__load()`, and `bpf_map_lookup_elem()`.

## Control Flow
The test opens `test_global_data.bpf.o` without loading, locates `.rodata`, allocates a zeroed buffer matching map value size, verifies a wrong-size initial value is rejected, sets the correct-size initial value, loads the object, reads the map back, compares bytes, then verifies a post-load override is rejected.

## Dependencies
Requires libbpf internal map initial-value support and the compiled global-data BPF object.

## Integration Points
Focuses on libbpf object preparation before kernel load, not BPF program execution.

## Risks
Memory allocation failures abort paths. The test assumes `.rodata` exists and is internal in the BPF object.

## Test/Build Signals
Passing signals are wrong-size rejection, successful pre-load override, successful object load, byte-for-byte map value match, and failed post-load override.
