# Research: sources/llvm-project/clang/test/Sema/preserve-call-conv.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/preserve-call-conv.c`
Semantic test for `preserve_most` and `preserve_all` calling conventions across x86_64/arm64 and Windows/non-Windows triples. It checks no-argument requirement, function-pointer compatibility, redeclaration mismatches, and invalid placement on structs. Integration is ABI-relevant type system enforcement.
