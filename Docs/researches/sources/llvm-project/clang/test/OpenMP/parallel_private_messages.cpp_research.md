# Research: sources/llvm-project/clang/test/OpenMP/parallel_private_messages.cpp

Source group: `group-005905-b293c461b053`
Grouped report: `Docs/researches/groups/group-005905-b293c461b053_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_private_messages.cpp`
- Purpose: diagnostics suite for `private(...)` on plain `parallel`.
- Important symbols/configuration: uses incomplete type `S1`, mutable/non-mutable const classes `S2`/`S3`, private-ctor classes `S4`/`S5`, threadprivate globals, namespace alias `B::x`, references, arrays, and explicit `shared`/`firstprivate` interactions.
- Dependencies: parser/sema `-verify` only under `-fopenmp` and `-fopenmp-simd`.
- Integration role: checks parser errors, valid variable-name forms, incomplete/const/threadprivate/shared restrictions, need for accessible default constructors for private copies, and conflicts with `shared`/`firstprivate`.
- Risks: some diagnostics depend on subtle distinctions such as “const-qualified variable without mutable fields cannot be private” vs “const-qualified variable cannot be private”. Changes in those rules/messages will ripple widely.
- Study notes: this is the plain-`parallel` analogue of the taskloop-simd private diagnostics file; comparing them shows where directive-specific rules diverge and where they are shared.
