# Research: sources/llvm-project/clang/test/CodeGenCXX/load-reference-metadata.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/load-reference-metadata.cpp`
- Purpose: verifies `!nonnull` and `!align` metadata on loads of references, including references to overaligned/virtual-base-containing objects.
- Important symbols/config: `struct S { char&; int&; F&; }`, `test(S&)`; external refs `B& b`, `B(&bb)[2]`; functions `test_external`, `test_deref_only`.
- Dependencies/integration: x86_64 Linux, `-O1 -disable-llvm-passes`; checks TBAA plus nonnull/alignment metadata on reference loads.
- Risks/study notes: optimization metadata correctness test; alignment differences through virtual inheritance and arrays are the interesting cases.
