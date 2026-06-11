# Research: sources/llvm-project/clang/test/CodeGenCXX/global-dtor-no-atexit.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/global-dtor-no-atexit.cpp`
- Purpose: verifies destructor registration when `-fno-use-cxa-atexit` is enabled, for globals and local statics.
- Important symbols/config: globals `A a, b;`, `func()` with `static A a1, a2;`; checks synthesized `__dtor_*` helpers and plain `atexit` usage.
- Dependencies/integration: x86_64 target, with and without `-mconstructor-aliases`; validates alternative runtime path when `__cxa_atexit` is disabled.
- Risks/study notes: runtime ABI sensitive; especially important for platforms that rely on `atexit` rather than `__cxa_atexit`.
