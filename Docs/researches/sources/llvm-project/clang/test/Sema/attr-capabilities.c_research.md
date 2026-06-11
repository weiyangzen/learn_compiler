# Research: sources/llvm-project/clang/test/Sema/attr-capabilities.c

Source group: `group-006048-b2057e6615c2`
Grouped report: `Docs/researches/groups/group-006048-b2057e6615c2_research.md`

## `sources/llvm-project/clang/test/Sema/attr-capabilities.c`
Purpose: C-side thread-safety capability attribute regression test under `-Wthread-safety`. Important symbols are capability-bearing types (`ThreadRole`, `Mutex`, `MutexUnion`, `CustomName`) and function annotations like `requires_capability`, `assert_capability`, `acquire_*`, `release_*`, `try_acquire_*`; it also checks boolean expressions over capabilities (`!`, `&&`, `||`). Integration role: verifies Sema accepts capability attributes only on supported declarations and diagnoses wrong arity, wrong argument types, and non-capability operands. Risks/study notes: several warnings intentionally document permissive/error-recovery behavior for argument-less method-only attributes and mixed expressions containing non-capability ints.
