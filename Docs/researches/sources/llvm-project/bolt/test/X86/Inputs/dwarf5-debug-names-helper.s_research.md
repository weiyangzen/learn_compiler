# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-debug-names-helper.s

## Purpose
This helper is a DWARF v5 `.debug_names` and type-deduplication fixture. It defines a global `fooint`, a function `foo()`, a local structure `Foo2Int`, and uses `Foo2a` from `header.h`, giving BOLT a compact index with functions, variables, base types, and structures.

## Important APIs/data structures
The exported symbols are `_Z3foov` and `fooint`. The debug information includes a compile unit for `/typeDedup/helper.cpp`, a second file entry for `header.h`, variable DIEs, a subprogram DIE for `foo`, local variables `fint` and `f`, structure DIEs for `Foo2Int` and `Foo2a`, pointer types, base types, `.debug_addr`, and `.debug_names`. The name index has seven buckets and seven names, including `_Z3foov`, `foo`, `fooint`, `Foo2Int`, `Foo2a`, `int`, and `char`.

## Control flow
The function `foo` sets up a frame, returns zero, and exits. The local variables exist for debug metadata; the generated code has no operational use of the structures.

## Dependencies
The fixture depends on C++ name mangling, DWARF v5 `.debug_names`, address indexes for both a data symbol and a function, and file-table entries for an included header.

## Integration points
BOLT must retain function and global variable symbols while preserving name-index entries that point to both code and type DIEs. This integrates with debug-name lookup, type-dedup test expectations, and line-table file identity.

## Risks
Because `.debug_names` stores hashes, bucket indexes, string offsets, DIE offsets, and abbreviation codes manually in assembly, any DIE layout change requires coordinated index updates. Stale offsets can make the name index decode incorrectly even if `.debug_info` itself is valid.

## Test/build signals
Useful signals are clean assembly, `_Z3foov` and `fooint` present, and post-BOLT `llvm-dwarfdump --debug-names` showing all seven expected names with valid DIE references.
