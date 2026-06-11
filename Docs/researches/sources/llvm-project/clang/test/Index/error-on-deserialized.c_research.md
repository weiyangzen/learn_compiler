# Research: sources/llvm-project/clang/test/Index/error-on-deserialized.c

Source group: `group-005829-6ad39068cf29`
Grouped report: `Docs/researches/groups/group-005829-6ad39068cf29_research.md`

## `sources/llvm-project/clang/test/Index/error-on-deserialized.c`
Purpose: verifies the `-Xclang -error-on-deserialized-decl=...` path through libclang when a declaration comes from deserialized preamble/PCH state. Integration: it writes a PCH for `targeted-top.h`, then expects an error mentioning `NestedVar1`, guarding diagnostic surfacing for deserialized entities.
