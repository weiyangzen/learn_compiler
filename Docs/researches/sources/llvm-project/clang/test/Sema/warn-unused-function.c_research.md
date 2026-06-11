# Research: sources/llvm-project/clang/test/Sema/warn-unused-function.c

Source group: `group-006060-b3a6baba302d`
Grouped report: `Docs/researches/groups/group-006060-b3a6baba302d_research.md`

## `sources/llvm-project/clang/test/Sema/warn-unused-function.c`
Covers `-Wunused-function`, `-Wunneeded-internal-declaration`, and used/unused attributes. Important cases include static functions only referenced in unevaluated contexts, forward declarations later defined with differing linkage forms, constructor/destructor attributes, function-pointer passing, recursive unused functions, and cleanup callbacks. Integration role is emission-eligibility and reachability of internal declarations.
