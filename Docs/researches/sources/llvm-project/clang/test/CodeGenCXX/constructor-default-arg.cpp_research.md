# Research: sources/llvm-project/clang/test/CodeGenCXX/constructor-default-arg.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/constructor-default-arg.cpp`
Checks that copy construction with default parameters always lowers to the full `X(const X&, int, int, int)` signature and evaluates `foo()` only when the defaulted `k` is needed. Key symbols are `X`, `foo`, and `main`; risk is default-argument handling on copy-init paths.
