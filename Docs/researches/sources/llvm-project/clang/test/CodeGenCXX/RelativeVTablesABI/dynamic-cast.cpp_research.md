# Research: sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/dynamic-cast.cpp

Source group: `group-005778-9ea2b12e2ae0`
Grouped report: `Docs/researches/groups/group-005778-9ea2b12e2ae0_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/dynamic-cast.cpp`
Purpose: verifies that the relative-vtable ABI does not change `dynamic_cast` semantics for upcast, downcast, self-cast, or `void*` cast. Key expectations are that trivial casts fold to identity, downcast still lowers to `__dynamic_cast`, and `dynamic_cast<void*>` computes the top object by reading the negative vtable slot (`offset_to_top`) as `i32`. Dependencies are Clang IRGen, RTTI symbols (`_ZTI*`), and the runtime helper `__dynamic_cast`; the main risk is ABI drift in negative-slot layout or missed fast-path optimizations.
