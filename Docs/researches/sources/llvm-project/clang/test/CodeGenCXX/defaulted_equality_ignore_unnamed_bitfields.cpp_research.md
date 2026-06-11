# Research: sources/llvm-project/clang/test/CodeGenCXX/defaulted_equality_ignore_unnamed_bitfields.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/defaulted_equality_ignore_unnamed_bitfields.cpp`
Purpose: ensures defaulted `operator==` ignores unnamed bitfields and only compares named storage bits. Important symbols are `A`, `B`, and their defaulted friend equality operators; checks mask out just the named bitfield bits before comparison. Study note: this is a semantic-desugaring correctness test with ABI-visible bit extraction.
