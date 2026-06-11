# Research: sources/llvm-project/clang/test/Modules/Inputs/Modified/B.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/Modified/B.h`
`@import ModA; int getB();`; tests import plus textual declaration after module updates. Risk/study: dependency edge to `ModA` is key.
