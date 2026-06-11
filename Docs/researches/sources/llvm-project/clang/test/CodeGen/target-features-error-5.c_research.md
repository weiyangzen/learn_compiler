# Research: sources/llvm-project/clang/test/CodeGen/target-features-error-5.c

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/target-features-error-5.c`
Purpose: same feature-mismatch diagnostic, but with TU-wide `+sse4.1` and a caller that locally disables it. `foo` is plain and therefore allowed globally; `bar` explicitly opts out and must error when flattening the call. Risk is local target masks not overriding translation-unit defaults.
