# Research: sources/llvm-project/clang/test/ExtractAPI/typedef_chain.c

Source group: `group-005821-fe87a50a23da`
Grouped report: `Docs/researches/groups/group-005821-fe87a50a23da_research.md`

## `sources/llvm-project/clang/test/ExtractAPI/typedef_chain.c`
Checks transitive typedef chains under Objective-C header mode with JSON diff. It verifies alias `type` fields point to the immediately previous alias (`MyIntInt -> MyInt`, `MyIntIntInt -> MyIntInt`) rather than collapsing straight to `int`, preserving the public typedef chain. Risk: consumers depending on alias layering would break if Clang canonicalized too aggressively.
