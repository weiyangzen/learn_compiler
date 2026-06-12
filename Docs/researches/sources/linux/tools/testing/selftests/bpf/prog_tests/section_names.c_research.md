# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/section_names.c

## Purpose
This test validates libbpf section-name parsing for program type and attach type inference across a large table of valid, invalid, legacy, and cgroup-specific section names.

## Important APIs/data structures
- `struct sec_name_test` stores a section name plus expected results for load-time program-type parsing and attach-type parsing.
- `tests[]` contains entries such as socket, kprobe/uprobe, classifier/action, tracepoint/raw tracepoint, XDP, LWT, cgroup variants, and Unix socket address hooks.
- `test_prog_type_by_name()` wraps `libbpf_prog_type_by_name()`.
- `test_attach_type_by_name()` wraps `libbpf_attach_type_by_name()`.

## Control flow
`test_section_names()` iterates the table and calls both helper checkers for each entry. Each checker compares return code first; on success it also compares the inferred program type and/or attach type against the expected table values.

## Dependencies
Requires libbpf section-name parser APIs and enum values from Linux BPF headers. No BPF object is loaded.

## Integration points
This is a pure libbpf compatibility regression test. The table encodes the accepted spelling contract for section names used throughout BPF programs and skeleton generation.

## Risks
Adding new aliases or changing parser behavior requires updating table expectations. Invalid entries intentionally expect errors, so broadening parser acceptance can make this test fail until expectations are revised.

## Test/build signals
Pass requires every table row's parser return code and inferred types to match `tests[]`.
