# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/test_btf_ext.c

## Purpose
This file verifies that libbpf's in-memory line and function information for a loaded BPF program matches the kernel-reported BTF extension metadata returned by `bpf_prog_get_info_by_fd()`.

## Important APIs/data structures
The test uses `struct bpf_prog_info`, arrays of `struct bpf_line_info` and `struct bpf_func_info`, `bpf_program__line_info()`, `bpf_program__line_info_cnt()`, `bpf_program__func_info()`, and `bpf_program__func_info_cnt()`. The generated `test_btf_ext` skeleton provides program `global_func`.

## Control flow
`test_btf_ext()` runs subtest `line_func_info`. The subtest opens and loads the skeleton, gets the fd for `global_func`, queries line info into a local array, fetches libbpf's line info pointer/count, queries function info into a local array, fetches libbpf's function info pointer/count, then asserts both counts and memory contents match. The skeleton is destroyed afterward.

## Dependencies
The file depends on BTF.ext generation for the BPF object, kernel support for returning line/func info through program info, libbpf program metadata accessors, `btf_helpers.h`, and `test_btf_ext.skel.h`.

## Integration points
It integrates generated skeleton loading, kernel BPF program info queries, and libbpf's retained BTF extension metadata. It checks that libbpf and kernel views of loaded program debug metadata remain synchronized.

## Risks
The local arrays are fixed at 128 records; unexpectedly larger metadata would not be fully represented. The variable names `libbbpf_*` are cosmetic but could obscure review. The test only covers one program, `global_func`.

## Test/build signals
Passing requires skeleton load, successful line and function info queries, non-null libbpf metadata pointers, equal record counts, and exact memory equality. Build requires BTF.ext sections in the generated object.
