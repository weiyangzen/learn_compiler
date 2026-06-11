# Research: sources/llvm-project/clang/test/CIR/CodeGen/static-local.cpp

Source group: `group-005061-9cb7958c2be6`
Grouped report: `Docs/researches/groups/group-005061-9cb7958c2be6_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/static-local.cpp`
Purpose: the main coverage file for function-scope static locals, including guards, inline functions, ctor/dtor registration, lambda references, self-references, reference-typed statics, arrays with dtors, and member-function cases. Important symbols are `cir.local_init` before lowering, guard globals `_ZGV...`, calls to `__cxa_guard_acquire`/`release` and `__cxa_atexit`, plus many `static_local_guard<"...">` globals. Integration role: this is a central regression suite for CIR lowering-prepare and LLVM lowering of C++ magic statics. Risks/study notes: the biggest failure modes are guard-attribute mismatches on `cir.get_global`, missing atomic acquire loads, wrong initialization ordering when one static references another, and correct dtor registration for non-trivial and array statics.
