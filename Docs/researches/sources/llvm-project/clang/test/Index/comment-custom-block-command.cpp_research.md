# Research: sources/llvm-project/clang/test/Index/comment-custom-block-command.cpp

Source group: `group-005828-5f9dc09c79ab`
Grouped report: `Docs/researches/groups/group-005828-5f9dc09c79ab_research.md`

## `sources/llvm-project/clang/test/Index/comment-custom-block-command.cpp`
Regression for custom block commands supplied via `-fcomment-block-commands=CustomCommand`, including PCH round-trip and XML/AST output. It ensures custom commands are parsed as block commands and serialized into discussion paragraphs rather than rejected as unknown.
