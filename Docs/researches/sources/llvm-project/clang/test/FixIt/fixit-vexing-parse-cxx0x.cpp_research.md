# Research: sources/llvm-project/clang/test/FixIt/fixit-vexing-parse-cxx0x.cpp

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/FixIt/fixit-vexing-parse-cxx0x.cpp`
Purpose: C++11 vexing-parse fix-it regression. Symbols/config: `X x();`, `Ptr p();`, `char16_t`, `char32_t`, initializer replacements using `{}`/`nullptr`/UTF literals. Deps/integration: parser ambiguity diagnostic. Risks/study: chosen default initializer depends on type category.
