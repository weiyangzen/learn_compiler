# Research: sources/llvm-project/lld/test/ELF/debug-names-parent-idx.s

## Purpose
Validates parent index generation in `.debug_names` for functions, namespaces, structures, base types, and overloaded/simple `foo` names across two CUs.

## Important APIs/Data Structures
Generated C++ fixture models `struct foo`, global `foo`, namespace `parent_test::foo`, `bar`, `main`, and base type `int`, with `DW_IDX_parent` as either flag-present or references to indexed parent entries.

## Control Flow
`split-file` creates `a.s` and `b.s`, both assembled and linked with `--debug-names`. `llvm-dwarfdump -debug-names` checks header counts, abbreviation forms, hash buckets, strings, die offsets, parent references, and compile-unit indexes.

## Dependencies
Requires x86, `split-file`, `llvm-mc`, `ld.lld`, `llvm-dwarfdump`, and `FileCheck`.

## Integration Points
Covers lld's parent-entry indexing, bucket construction, string table offsets, and multi-CU name-index generation for C++ scopes.

## Risks
Parent references are offset-sensitive; a wrong parent entry can break debugger lookup for scoped names or overloads.

## Test/Build Signals
The output `.debug_names` has CU count 2, name count 9, the checked abbreviations, and `parent_test::foo` entries whose `DW_IDX_parent` points to the indexed namespace entry.
