# Research: sources/llvm-project/clang/test/CodeGenCXX/lambda-this-2.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/lambda-this-2.cpp`
- Purpose: verifies CodeView debug info for lambdas capturing `this` and locals by copy on MSVC ABI.
- Important symbols/config: `Foo::foo()` captures `a` through `this` and local `aa`; `main` invokes it.
- Dependencies/integration: x86_64 Windows MSVC, `-gcodeview`; `CHECK` inspects debug metadata members `__this`, `aa`, and `operator()`.
- Risks/study notes: debug-info quality test rather than IR semantics.
