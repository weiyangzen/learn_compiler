# Research: sources/linux/tools/testing/selftests/bpf/btf_helpers.c

## Purpose
Formats and validates BTF types in raw and C-dump forms for BPF selftests.

## Important APIs/data structures
Implements `fprintf_btf_type_raw()`, `btf_type_raw_dump()`, `btf_validate_raw()`, and `btf_type_c_dump()`. Static helpers map BTF kind, integer encoding, variable linkage, and function linkage values to strings.

## Control flow
Raw formatting fetches a type by id, prints its kind/name, then switches by kind to print fields, params, enum values, datasec records, tags, and type references. Validation compares dumps against expected strings using test assertions. C dumping creates a `btf_dump` instance and dumps every type into a fixed buffer.

## Dependencies
Uses libbpf BTF APIs, `fmemopen`, `vfprintf`, and `test_progs.h` assertions.

## Integration points
Included in tests that compare exact BTF encoder/dumper output.

## Risks
Dumps use static 16 KiB buffers that are overwritten by subsequent calls. Exact-string validation is sensitive to libbpf formatting changes.

## Test/build signals
Passing tests show expected raw/C dumps and no `btf_dump__new` or `btf_dump__dump_type` errors.
