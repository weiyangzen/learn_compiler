# Research: sources/llvm-project/clang/test/Misc/serialized-diags-no-category.c

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Misc/serialized-diags-no-category.c`
Checks serialized handling of fatal/error diagnostics lacking categories under `-ferror-limit=1`; two `#error`s create one emitted error plus count metadata. Role is category-nullability coverage. Risk/study: exact count semantics depend on serializer behavior under early termination.
