# Research: sources/llvm-project/clang/test/CodeGenCXX/member-expr-references-variable.cpp

Source group: `group-005789-0af2d96b0107`
Grouped report: `Docs/researches/groups/group-005789-0af2d96b0107_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/member-expr-references-variable.cpp`
Tests member expressions that reference `constexpr static` data members rather than instance storage: `Struct::name`, `complexValue`, and reference `agg`, used through type, object, pointer, reference, temporary, and returned pointer expressions. The IR checks confirm no per-object field lookup for these members beyond evaluating the base expression, while complex literals and aggregate reference globals lower correctly; risk is accidental instance access or incorrect temporary/reference materialization.
