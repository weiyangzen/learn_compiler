# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/libbpf_str.c

## Purpose
Tests libbpf string conversion helpers for BPF attach types, link types, map types, and program types.

## Important APIs/Data Structures
Uses `libbpf_bpf_attach_type_str`, `libbpf_bpf_link_type_str`, `libbpf_bpf_map_type_str`, `libbpf_bpf_prog_type_str`, kernel BTF enum lookup helpers, and a local `uppercase()` utility to derive expected enum labels.

## Control Flow
Each named subtest parses BTF, resolves enum IDs for one BPF enum category, calls the corresponding libbpf string function, uppercases the returned string, and compares it against the BTF enum name.

## Dependencies
Depends on BTF enum definitions matching libbpf conversion tables and on ctype string handling. It requires libbpf to know every enum value under test.

## Integration Points
Provides userspace libbpf API coverage inside prog_tests, ensuring diagnostic/stringification helpers stay synchronized with kernel BPF enums.

## Risks
New enum values can break the test if libbpf string tables are not updated. The uppercase normalization assumes naming conventions remain compatible.

## Test/Build Signals
Subtests are `bpf_attach_type_str`, `bpf_link_type_str`, `bpf_map_type_str`, and `bpf_prog_type_str`. Passing requires BTF parsing, positive enum IDs, non-null string conversions, and exact normalized string equality.
