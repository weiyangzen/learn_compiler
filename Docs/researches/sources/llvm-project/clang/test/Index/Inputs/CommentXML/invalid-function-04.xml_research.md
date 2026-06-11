# Research: sources/llvm-project/clang/test/Index/Inputs/CommentXML/invalid-function-04.xml

Source group: `group-005828-5f9dc09c79ab`
Grouped report: `Docs/researches/groups/group-005828-5f9dc09c79ab_research.md`

## `sources/llvm-project/clang/test/Index/Inputs/CommentXML/invalid-function-04.xml`
Negative CommentXML case where `<Term>` contains only whitespace, exercising trimming/blank-content rejection rather than simple missing-node rejection. Risk area is whitespace normalization in XML comment parsing.
