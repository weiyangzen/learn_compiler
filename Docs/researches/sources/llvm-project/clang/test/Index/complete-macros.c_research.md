# Research: sources/llvm-project/clang/test/Index/complete-macros.c

Source group: `group-005829-6ad39068cf29`
Grouped report: `Docs/researches/groups/group-005829-6ad39068cf29_research.md`

## `sources/llvm-project/clang/test/Index/complete-macros.c`
Purpose: macro-completion test for defined/undefined macros, included-header macros, expression-context ranking, and variadic macro signature formatting. Integration/risk: it contrasts non-editing and editing+caching behavior and confirms internal guard macros from headers are not surfaced as user completions.
