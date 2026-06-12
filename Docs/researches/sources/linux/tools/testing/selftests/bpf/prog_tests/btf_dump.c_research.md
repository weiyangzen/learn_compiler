# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/btf_dump.c

## Purpose
Tests BTF-to-C dumping and BTF type-data formatting. It validates generated C declarations from object BTF, incremental dumping state, type tags/attributes, scalar and composite value rendering, strings, variables, and datasec output.

## Important APIs/data structures
Key APIs are `btf__parse_elf`, `btf__parse`, `libbpf_find_kernel_btf`, `btf_dump__new`, `btf_dump__dump_type`, `btf_dump__dump_type_data`, `btf__find_by_name`, `btf__resolve_size`, and `btf_dump_type_data_opts`. Local structures include `btf_dump_test_case`, `test_ctx`, and `btf_dump_string_ctx`.

## Control flow
`test_btf_dump()` first diffs generated C dumps for several `.bpf.o` fixtures against expected output embedded in source files. It then runs hand-built incremental and type-tag tests, loads kernel BTF for type-data rendering subtests, and finally parses `xdping_kern.bpf.o` for datasec data.

## Dependencies
Depends on test fixture object files, expected-output source files under `progs/`, kernel BTF, libc `open_memstream`, temporary files, `awk`, and `diff`.

## Integration points
Provides broad coverage for libbpf dump APIs used by tools that render BTF as C or inspect live typed data. It integrates external fixture files through filesystem paths and kernel BTF through `libbpf_find_kernel_btf`.

## Risks
Output is exact-string sensitive, so formatting changes in libbpf or compiler-emitted BTF can break tests. Kernel BTF differences can skip or alter coverage for types such as `file_operations`, `fs_context`, and `sk_buff`.

## Test/build signals
Primary signals are successful fixture parsing, zero diff exit status, exact dumped strings, correct `-E2BIG` overflow behavior, and return sizes from `btf_dump__dump_type_data`.
