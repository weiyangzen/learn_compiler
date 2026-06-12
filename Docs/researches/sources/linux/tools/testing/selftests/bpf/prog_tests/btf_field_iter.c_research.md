# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/btf_field_iter.c

## Purpose
Tests libbpf's internal BTF field iterator over type-reference fields and string-offset fields for all supported BTF kinds.

## Important APIs/data structures
Uses `struct btf`, `struct btf_type`, `struct btf_field_iter`, `btf_field_iter_init`, `btf_field_iter_next`, `btf_type_by_id`, `btf__str_by_offset`, BTF construction APIs, and a local `field_data` expectation table.

## Control flow
`test_btf_field_iter()` creates an empty BTF, adds ints, pointer, array, struct, union, enum, fwd, typedef, qualifiers, function prototype/function, variables, float, tags, enum64, and datasec. It validates the raw BTF and then iterates every type twice: once for strings and once for type IDs, comparing against `fields[]`.

## Dependencies
Depends on `btf_helpers.h` for raw validation and `bpf/libbpf_internal.h` for field iterator access.

## Integration points
Targets libbpf internal iteration used by operations that need to traverse BTF metadata generically, such as copying, remapping, sanitizing, or deduplicating types.

## Risks
The expectation table is tightly coupled to type IDs and BTF kind layouts. Adding new field categories or changing iterator semantics requires updating both ID and string expectations.

## Test/build signals
Signals include successful iterator initialization, exact string matches, exact referenced type ID matches, and end-of-iteration checks using null string and zero ID sentinels.
