# Research: sources/llvm-project/clang/test/Frontend/Inputs/line-directive.h

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/Frontend/Inputs/line-directive.h`
Purpose: line-remapped warning fixture. Symbols/config: `#line 10 "foo.h"`, `foo(void);`. Deps/integration: tests whether system-header treatment follows remapped filename. Risks/study: similar to system-header-prefix remap case.
