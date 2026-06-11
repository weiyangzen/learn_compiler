# Research: sources/llvm-project/clang/test/Index/complete-hiding.c

Source group: `group-005829-6ad39068cf29`
Grouped report: `Docs/researches/groups/group-005829-6ad39068cf29_research.md`

## `sources/llvm-project/clang/test/Index/complete-hiding.c`
Purpose: lookup-hiding regression for local variables/types shadowing globals and structs during completion. Study note: it verifies value and tag namespaces are handled separately, so local `StructA`/`ValueA` suppress outer matches while unrelated globals or struct tags remain visible where valid.
