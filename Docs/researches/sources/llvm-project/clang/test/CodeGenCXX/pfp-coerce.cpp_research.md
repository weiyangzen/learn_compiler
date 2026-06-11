# Research: sources/llvm-project/clang/test/CodeGenCXX/pfp-coerce.cpp

Source group: `group-005792-b49292ce8be9`
Grouped report: `Docs/researches/groups/group-005792-b49292ce8be9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/pfp-coerce.cpp`
Purpose: tests ABI coercion for PFP-instrumented structs/unions passed and returned by value, including `trivial_abi` non-trivial types. Important symbols: `Pointer`, `PointerUnion`, `TrivialAbiPointer`, and functions `pass_*`, `return_*`, `returned_*`; checks assert struct-to-`[2 x i64]` coercion, memcpy plus protected-field re-signing, and destructor handling. Dependencies/integration: experimental PFP attr/ABI/tagging on AArch64. Risks/study notes: this is an ABI-shaping test; copying/coercion bugs here would silently corrupt protected pointers.
