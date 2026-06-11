# Research: sources/llvm-project/clang/test/Sema/attr-nomerge.cpp

Source group: `group-006049-6f7c267cfa1e`
Grouped report: `Docs/researches/groups/group-006049-6f7c267cfa1e_research.md`

## `sources/llvm-project/clang/test/Sema/attr-nomerge.cpp`
Purpose: Sema coverage for `[[clang::nomerge]]` on statements, functions, and variables, including ignored/no-call cases and bad placements. Key cases are statement-call wrapping, rejected arguments, invalid label placement, and warning when applied to a non-function-pointer variable; risk is in distinguishing declaration-vs-statement semantics cleanly.
