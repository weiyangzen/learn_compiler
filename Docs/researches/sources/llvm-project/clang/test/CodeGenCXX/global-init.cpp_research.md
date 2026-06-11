# Research: sources/llvm-project/clang/test/CodeGenCXX/global-init.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/global-init.cpp`
- Purpose: comprehensive regression suite for global dynamic initialization, deferred constant initialization, weak globals, RTTI/dynamic_cast side effects, and init-function attributes.
- Important symbols/config: globals `a/b/c/d`, namespaces `test1`..`test7`, PR cases `PR5974`, `PR9570`; multiple RUN lines vary language standard, exceptions, frame-pointer, and `-fno-builtin`.
- Dependencies/integration: Darwin x86_64, `__cxa_atexit`, RTTI, volatile loads, guard variables, deferred initializer helpers, synthetic `_GLOBAL__sub_I_...`.
- Risks/study notes: one of the densest integration tests here; highly brittle but valuable for studying which initializers are emitted immediately, deferred, optimized away, or marked `nounwind` / `"no-builtins"` / frame-pointer attributes.
