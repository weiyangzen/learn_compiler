# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/metadata.c

## Purpose
Tests BPF metadata maps in used and unused forms. It verifies that the program holds a reference to the rodata metadata map and that skeleton-accessible metadata values match expectations.

## Important APIs/data structures
Uses `metadata_unused.skel.h`, `metadata_used.skel.h`, `bpf_prog_get_info_by_fd`, `bpf_map_get_info_by_fd`, map ID arrays in `bpf_prog_info`, and `bpf_prog_bind_map`.

## Control flow
`prog_holds_map()` compares a map's kernel ID with the program's listed map IDs. Each subtest loads its skeleton, verifies the program holds the rodata map, checks metadata string/integer values (`foo`/`1` for unused, `bar`/`2` for used), and rebinds the metadata map to the program expecting success.

## Dependencies
Requires generated skeletons, rodata metadata maps, and kernel support for program map ID introspection and `bpf_prog_bind_map`.

## Integration points
Covers libbpf skeleton metadata exposure and kernel program-to-map reference reporting.

## Risks
`prog_holds_map()` allocates based on `nr_map_ids`; introspection failures return negative errno. Expected metadata literals are defined by the companion BPF objects.

## Test/build signals
Passing signals are map-ID membership, exact metadata values, and successful repeated `bpf_prog_bind_map()`.
