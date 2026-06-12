# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/btf_write.c

## Purpose
Validates libbpf's writable BTF construction APIs, BTF-to-BTF appending, split-BTF appending, and deduplication after merging split BTFs.

## Important APIs/data structures
Uses `btf__add_str`, `btf__find_str`, every major `btf__add_*` constructor, accessors such as `btf_members`, `btf_enum`, `btf_params`, `btf_var_secinfos`, `btf_enum64`, `btf__add_btf`, and `btf__dedup`.

## Control flow
`gen_btf()` constructs one BTF containing ints, modifiers, arrays, structs, unions, enums, fwd declarations, typedefs, funcs, vars, datasecs, tags, and enum64s while checking each record. `test_btf_add()` validates one BTF. `test_btf_add_btf()` appends a second BTF and validates remapped IDs. `test_btf_add_btf_split()` merges two split BTFs over a shared base and dedups a duplicate typedef.

## Dependencies
Depends on libbpf BTF writer APIs and `btf_helpers.h`.

## Integration points
Covers APIs used by tools that synthesize or merge BTF programmatically, including bpftool-like split-BTF merge flows.

## Risks
Type ID remapping is the major risk when appending. The test also intentionally checks invalid inputs, so constructor validation changes can affect expected errors.

## Test/build signals
Signals are exact IDs, accessor field checks, raw dump validation, expected errors for invalid inputs, first appended ID values, and type counts before and after deduplication.
