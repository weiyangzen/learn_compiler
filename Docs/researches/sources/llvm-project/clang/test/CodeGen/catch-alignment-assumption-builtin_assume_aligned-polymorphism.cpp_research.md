# Research: sources/llvm-project/clang/test/CodeGen/catch-alignment-assumption-builtin_assume_aligned-polymorphism.cpp

Source group: `group-005759-8884ab781fad`
Grouped report: `Docs/researches/groups/group-005759-8884ab781fad_research.md`

## `sources/llvm-project/clang/test/CodeGen/catch-alignment-assumption-builtin_assume_aligned-polymorphism.cpp`
Purpose: combines C++ multiple inheritance pointer adjustment with `__builtin_assume_aligned`, ensuring UBSan first validates the base-class cast and then validates the new alignment assumption. Important symbols/configuration: `struct C : A, B {}`, cast `(B*)c`, and `__builtin_assume_aligned(..., 8)`. Dependencies/integration: mixes type-mismatch sanitizer for the base adjustment with alignment-assumption sanitizer and final `llvm.assume`. Risks/study notes: this is a subtle sequencing test; the cast result’s alignment is different from the original object’s natural alignment because of base offsetting.
