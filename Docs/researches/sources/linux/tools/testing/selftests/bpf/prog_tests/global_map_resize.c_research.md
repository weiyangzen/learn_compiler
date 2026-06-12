# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/global_map_resize.c

## Purpose
Validates resizing libbpf-created global data-section maps before load, preserving initial values, updating skeleton pointers, and clearing BTF metadata for unsupported resize shapes.

## Important APIs/Data Structures
Uses `test_global_map_resize.skel.h`, `bpf_map__set_value_size()`, `bpf_map__value_size()`, `bpf_map__initial_value()`, BTF key/value type ID accessors, global maps `bss`, `data_custom`, `data_percpu_arr`, and multiple invalid data sections.

## Control Flow
BSS and data subtests open the skeleton, set initial array entries, resize maps to page-based sizes, refresh initial-value pointers, fill arrays, set rodata lengths and PID, load/attach, trigger syscalls, and compare sums. The invalid subtest resizes sections that do not map cleanly to a trailing array and checks BTF metadata is cleared.

## Dependencies
Requires libbpf global map resizing support, syscall-triggered BPF programs, and possible CPU count for per-CPU map sizing.

## Integration Points
Targets libbpf skeleton map metadata, global data-section initialization, and verifier-visible BTF preservation/clearing.

## Risks
Pointer fields in the skeleton must be refreshed after resizing. Array length calculations depend on struct layout and page size.

## Test/Build Signals
Passing signals include successful resize, preserved first element, expected sum after trigger syscall, per-CPU resize success, and BTF IDs cleared for invalid resize cases.
