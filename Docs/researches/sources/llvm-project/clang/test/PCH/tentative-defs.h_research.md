# Research: sources/llvm-project/clang/test/PCH/tentative-defs.h

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/tentative-defs.h`
Header with tentative definitions `int variable;` and `int incomplete_array[];`. This is pure data-definition state for the companion emission test. Risk is multiple-emission after deserialization.
