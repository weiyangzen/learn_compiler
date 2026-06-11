# Research: sources/llvm-project/clang/test/Sema/attr-only-in-default-eval.cpp

Source group: `group-006049-6f7c267cfa1e`
Grouped report: `Docs/researches/groups/group-006049-6f7c267cfa1e_research.md`

## `sources/llvm-project/clang/test/Sema/attr-only-in-default-eval.cpp`
Purpose: verifies `available_only_in_default_eval_method` is restricted to typedefs/type aliases. It probes invalid attachment to classes, structs, functions, and type positions; study note: this is mostly subject-placement enforcement for a niche attribute.
