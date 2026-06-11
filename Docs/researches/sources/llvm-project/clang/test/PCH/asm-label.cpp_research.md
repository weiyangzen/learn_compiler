# Research: sources/llvm-project/clang/test/PCH/asm-label.cpp

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/asm-label.cpp`
Purpose: regression for PCH round-trip of `asm goto` with labels inside a function template. Important symbols are `MyMethod`, label `some_path`, and `asm goto` operands referring to that label; `test()` instantiates it after PCH import. Dependencies/integration: GNU inline asm, labels-as-values/goto semantics, and template body serialization. Risk/study note: label references inside inline asm are easy to break because they bind to statement-local AST nodes.
