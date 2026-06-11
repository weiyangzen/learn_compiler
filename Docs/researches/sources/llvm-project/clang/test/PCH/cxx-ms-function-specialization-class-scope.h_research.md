# Research: sources/llvm-project/clang/test/PCH/cxx-ms-function-specialization-class-scope.h

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/cxx-ms-function-specialization-class-scope.h`
Purpose: class-template fixture using Microsoft-only in-class explicit specializations. Important symbols are template ctor `B(U)`, specialized ctor `B(int)`, template member `f(U)`, specialized `f(int)`, and ordinary overload `f(int)`. Dependencies/integration: MS extension parsing and overload resolution. Risk/study note: warnings are expected and are part of the behavior being preserved.
