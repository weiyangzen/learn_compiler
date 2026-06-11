# Research: sources/llvm-project/clang/test/Modules/Inputs/CmdLine.framework/Headers/CmdLine.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/CmdLine.framework/Headers/CmdLine.h`
Header whose API changes under `FOO_RETURNS_INT_PTR`; `foo` returns `int*` or `float*`. Role is module-cache invalidation/config-macro sensitivity fixture. Risk/study: macro-controlled signature drift is intentional.
