# Research: sources/llvm-project/clang/test/CodeGenCXX/aix-static-init-temp-spec-and-inline-var.cpp

Source group: `group-005779-f4b4783ba563`
Grouped report: `Docs/researches/groups/group-005779-f4b4783ba563_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/aix-static-init-temp-spec-and-inline-var.cpp`
- Purpose: Exercises AIX handling of inline variables, variable templates, template static data members, and explicit specializations with nontrivial construction/destruction.
- Key points: `test1::t0`, variable template `t1<T>`, inline variable `t2`, and `test2::A<T>::instance` generate guard variables, per-object ctor/dtor thunks, `atexit`/`unatexit` finalizers, and `_GLOBAL__sub_I__`/`_GLOBAL__D_a`; `foo()` references `t1<int>` to force instantiation. Risks/study notes: this file is dense with AIX-specific static-init plumbing and is good for studying which entities use `__cxa_guard_*` versus simple one-byte guards.
