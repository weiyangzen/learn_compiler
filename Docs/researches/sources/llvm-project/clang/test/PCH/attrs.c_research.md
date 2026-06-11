# Research: sources/llvm-project/clang/test/PCH/attrs.c

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/attrs.c`
Purpose: attribute merge/overloadability test across PCH. Important symbols are `f(int)` with `visibility("default"), overloadable`, `g(int)` with `abi_tag` and `no_sanitize`, and later unmarked `float f(float); double f(double);` producing an overloadability error. Dependencies/integration: decl attribute persistence and overload rules. Risk/study note: demonstrates that imported attributes continue to affect later redeclarations.
