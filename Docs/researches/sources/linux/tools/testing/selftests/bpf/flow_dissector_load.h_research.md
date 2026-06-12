# Research: sources/linux/tools/testing/selftests/bpf/flow_dissector_load.h

## Purpose
Provides `bpf_flow_load()` for loading flow dissector BPF objects and preparing tail-call program arrays.

## Important APIs/data structures
`bpf_flow_load(obj, path, prog_name, map_name, keys_map_name, prog_fd, keys_fd)` loads an object, finds the main program, program-array map, optional keys map, and fills the program array with other program fds.

## Control flow
It calls `bpf_prog_test_load()` with `BPF_PROG_TYPE_FLOW_DISSECTOR`, resolves the named program and maps, then iterates over all programs in the object, inserting non-main program fds into the program array.

## Dependencies
Includes libbpf, `bpf/bpf.h`, and `testing_helpers.h`.

## Integration points
Used by `flow_dissector_load.c` and tests that need flow dissector tail-call setup.

## Risks
Program-array order follows object iteration order, so BPF-side tail-call indexes must match. Missing names or negative fds return `-1`.

## Test/build signals
A zero return with valid `prog_fd` and optional `keys_fd` indicates successful preparation.
