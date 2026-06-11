# Research: sources/llvm-project/clang/test/Modules/Inputs/misplaced/misplaced-a.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/misplaced/misplaced-a.h`
Includes `misplaced-b.h` inside `namespace A::B`, expecting error that module import appears within namespace. Role is misplaced-import diagnostic fixture. Risk/study: namespace nesting is intentional.
