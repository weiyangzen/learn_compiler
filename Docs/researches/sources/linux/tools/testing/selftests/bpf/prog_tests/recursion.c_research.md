# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/recursion.c

## Purpose
This test validates recursion prevention/accounting for BPF programs triggered by map delete operations.

## Important APIs/data structures
- Uses `recursion.skel.h` with maps `hash1` and `hash2`, program `on_delete`, and BSS counters `pass1`/`pass2`.
- Reads `struct bpf_prog_info.recursion_misses` via `bpf_prog_get_info_by_fd()`.

## Control flow
The skeleton is loaded and attached. The test deletes key zero from `hash1` twice and expects `pass1` to increment from 0 to 2, then repeats with `hash2` and `pass2`. It then queries program info for `on_delete` and expects exactly two recursion misses.

## Dependencies
Requires generated skeleton, map-delete-triggered BPF callbacks as implemented by the BPF side, and kernel support for `recursion_misses` in program info.

## Integration points
The test uses map syscalls to trigger BPF logic and program info to validate kernel recursion accounting.

## Risks
The expected recursion miss count is tightly coupled to the BPF program's call graph and trigger count. If callbacks or accounting semantics change, both BSS counters and prog info expectations may need revision.

## Test/build signals
Pass requires skeleton load/attach, expected BSS counter increments after map deletes, successful program info query, and `recursion_misses == 2`.
