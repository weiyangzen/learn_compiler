# Research: sources/llvm-project/clang/test/Sema/thread-specifier.c

Source group: `group-006057-871369dad0fa`
Grouped report: `Docs/researches/groups/group-006057-871369dad0fa_research.md`

## `sources/llvm-project/clang/test/Sema/thread-specifier.c`
- Purpose: comprehensive validation of `__thread`, `_Thread_local`, and `thread_local` spelling/placement rules across C, C11, GNU, and C++ modes.
- Important symbols/configuration: globals `t1..t18`, local cases in `f`, constant-expression/initializer checks for `thread_int`, `non_const_init`, and C++ object lifetime tests with `S` / `HasCtor`.
- Dependencies/integration: many `%clang_cc1` runs with macros redefining `__thread` to `_Thread_local` or `thread_local`; exercises storage duration, linkage consistency, and initialization rules.
- Risks/study notes: highly mode-specific; good study file for the semantic split between GNU TLS spelling and standard thread-local storage.
