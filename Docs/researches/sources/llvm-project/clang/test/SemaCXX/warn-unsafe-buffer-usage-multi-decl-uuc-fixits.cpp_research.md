# Research: sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-multi-decl-uuc-fixits.cpp

Source group: `group-006085-b95e6bbab439`
Grouped report: `Docs/researches/groups/group-006085-b95e6bbab439_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-multi-decl-uuc-fixits.cpp`
Parseable-fixit coverage for “unsafe use container” style control-flow cases where assignments happen inside `if` bodies, `if` conditions, or call arguments. `bar(int*)` is only a sink; the actual target is whether grouped declarations are rewritten when later buffer access makes them unsafe. Risk: condition-only assignments with no unsafe use intentionally stay silent.
