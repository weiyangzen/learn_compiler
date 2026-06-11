# Research: sources/llvm-project/clang/test/Index/Inputs/CommentXML/invalid-function-01.xml

Source group: `group-005828-5f9dc09c79ab`
Grouped report: `Docs/researches/groups/group-005828-5f9dc09c79ab_research.md`

## `sources/llvm-project/clang/test/Index/Inputs/CommentXML/invalid-function-01.xml`
Negative CommentXML fixture: a `<Function>` with an empty `<Parameters>` block, used to ensure the XML/schema validator rejects missing parameter entries. Integration is as parser/schema input; study note: parameter lists appear structurally present but semantically incomplete.
