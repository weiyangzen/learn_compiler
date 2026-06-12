# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/btf_split.c

## Purpose
Tests single-level and multi-level split BTF creation, C dumping, raw serialization, and reparsing.

## Important APIs/data structures
Uses `struct btf`, `btf__new_empty`, `btf__new_empty_split`, `btf__set_pointer_size`, `btf__raw_data`, `btf__parse`, `btf__parse_split`, `btf_dump__new`, `btf_dump__dump_type`, and temporary raw BTF files.

## Control flow
`test_btf_split()` runs `__test_btf_split(false)` and `__test_btf_split(true)`. The helper builds base BTF with `int`, pointer, and `struct s1`, then split BTF with `struct s2`, and optionally a second split with `union u1`. It dumps expected C, writes raw BTFs, reparses base/split/multisplit, and compares parsed type records to originals.

## Dependencies
Depends on libbpf BTF and dump APIs, `mkstemp`, raw file I/O, and `open_memstream`.

## Integration points
Exercises the model used by module or layered BTFs where later BTF blobs refer to earlier base blobs.

## Risks
Pointer size inheritance and type ID visibility across layers are the core risk areas. Exact C dump and `memcmp` comparisons are sensitive to BTF record layout changes.

## Test/build signals
Pass signals are inherited pointer size, missing split types from base, exact C output, successful parsing of raw base/split files, equal type counts, and byte-equivalent type records.
