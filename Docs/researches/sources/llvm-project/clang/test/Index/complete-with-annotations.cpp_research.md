# Research: sources/llvm-project/clang/test/Index/complete-with-annotations.cpp

Source group: `group-005829-6ad39068cf29`
Grouped report: `Docs/researches/groups/group-005829-6ad39068cf29_research.md`

## `sources/llvm-project/clang/test/Index/complete-with-annotations.cpp`
Purpose: completion output must preserve `annotate` attributes attached to fields, access specifiers, and members. Study note: it shows how annotations from the access section propagate onto enclosed members, which is ABI-irrelevant but important for tooling metadata fidelity.
