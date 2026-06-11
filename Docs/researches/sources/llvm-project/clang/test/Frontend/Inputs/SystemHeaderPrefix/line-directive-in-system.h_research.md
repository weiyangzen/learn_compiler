# Research: sources/llvm-project/clang/test/Frontend/Inputs/SystemHeaderPrefix/line-directive-in-system.h

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/Frontend/Inputs/SystemHeaderPrefix/line-directive-in-system.h`
Purpose: system-header-prefix fixture with `#line` remapping. Symbols/config: `#line 1 "foo.h"`, `foo(void);`. Deps/integration: tests how remapped filenames interact with system-header suppression. Risks/study: line directives can confuse header classification.
