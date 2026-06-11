# Research: sources/llvm-project/clang/test/CodeGenCXX/member-call-parens.cpp

Source group: `group-005789-0af2d96b0107`
Grouped report: `Docs/researches/groups/group-005789-0af2d96b0107_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/member-call-parens.cpp`
A minimal parser/codegen sanity test ensuring extra parentheses around member calls and pointer-to-member calls do not break IR generation, with `((x.a))()` and `((x.*&A::a))()`. Its role is mostly front-end expression handling; the commented pseudo-destructor line documents a known Sema limitation rather than codegen behavior.
