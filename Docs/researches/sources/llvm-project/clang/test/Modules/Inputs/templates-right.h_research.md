# Research: sources/llvm-project/clang/test/Modules/Inputs/templates-right.h

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/templates-right.h`
Purpose: right-side counterpart to `templates-left.h`, with slightly different declaration coverage (`Vector` definition, extra `defineListLongRight`). Dependency: `@import templates_top`. Role: second source of potentially mergeable template AST nodes. Risk: differences are deliberate to probe merge/update behavior.
