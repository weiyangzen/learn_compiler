# Research: sources/llvm-project/clang/test/Modules/var-init-side-effects.cpp

Source group: `group-005841-138995ee7dca`
Grouped report: `Docs/researches/groups/group-005841-138995ee7dca_research.md`

## `sources/llvm-project/clang/test/Modules/var-init-side-effects.cpp`
- Purpose: tests cross-module use of an exported inline variable with initializer side effects in a two-module C++20 pipeline.
- Important symbols/configuration: `Foo.cppm` exports `class S` and inline variable `s = S{}`; `Bar.cppm` imports `Foo` and returns `s` from `bar()`.
- Dependencies/integration: explicit staged build of `Foo.pcm`, `Bar.pcm`, then object emission from the `Bar` PCM.
- Risks/study notes: ABI/codegen relevant because inline variable materialization and initialization must remain correct when consumed from another module and emitted from PCM.
