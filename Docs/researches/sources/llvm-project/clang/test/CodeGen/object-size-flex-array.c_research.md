# Research: sources/llvm-project/clang/test/CodeGen/object-size-flex-array.c

Source group: `group-005772-78372921834f`
Grouped report: `Docs/researches/groups/group-005772-78372921834f_research.md`

## `sources/llvm-project/clang/test/CodeGen/object-size-flex-array.c`
Purpose: checks `__builtin_object_size` and `__builtin_dynamic_object_size` results for flexible-array-like members under all `-fstrict-flex-arrays` modes.  
Important symbols/configuration: `foo_t`, `foo0_t`, `foo1_t`, `foo2_t`, plus non-trailing variants `foofoo*`; functions `bar*`, `dyn_bar*`, `babar*`.  
Dependencies/integration: constant evaluator/object-size analysis plus frontend interpretation of `[0]`, `[1]`, `[2]`, and true flexible arrays under strictness levels 0-3.  
Risks/study notes: very good matrix for strict-flex-array semantics; differences are policy-driven and easy to regress.
