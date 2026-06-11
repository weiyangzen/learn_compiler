# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/Symbolize/Markup.h

Source group: `group-006188-f96ba95e0760`
Grouped report: `Docs/researches/groups/group-006188-f96ba95e0760_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/Symbolize/Markup.h`
Parser/data model for log symbolizer markup. Important types are `MarkupNode` and `MarkupParser`, with support for ordinary text, tagged elements with fields, multiline tags, and ANSI SGR detection via `Regex`. Dependencies include `StringSet`, `SmallVector`, and regex support. Integration-wise this is the front end for post-processing symbolizer-marked logs. Risk/study note: returned `StringRef`s can alias current input or internal multiline buffers, so caller lifetime discipline matters.
