# Research: sources/llvm-project/clang/test/Index/Inputs/CommentXML/invalid-function-09.xml

Source group: `group-005828-5f9dc09c79ab`
Grouped report: `Docs/researches/groups/group-005828-5f9dc09c79ab_research.md`

## `sources/llvm-project/clang/test/Index/Inputs/CommentXML/invalid-function-09.xml`
Negative parameter-direction fixture where the `<Direction>` body is `aaa` instead of an allowed direction token like `in`/`out`/`in,out`. Study note: content enums are validated separately from the `isExplicit` attribute.
