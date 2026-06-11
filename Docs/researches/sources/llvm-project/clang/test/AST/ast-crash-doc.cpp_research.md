# Research: sources/llvm-project/clang/test/AST/ast-crash-doc.cpp

Source group: `group-005014-167549e6fa97`
Grouped report: `Docs/researches/groups/group-005014-167549e6fa97_research.md`

## `sources/llvm-project/clang/test/AST/ast-crash-doc.cpp`
Purpose: regression for a documentation-processing crash in module/PCH-like loading when a header with docs disappears after module build. Config uses `-emit-module`, a `module.modulemap`, then deletes `Inputs/b.h` before running `-Wdocumentation -ast-dump-all`; `foo()` is declared only in the removed header and referenced from `test.cpp`. Integration is modules plus comment loading/error recovery; risk is environment sensitivity around module cache behavior, but the test only requires surviving to `TranslationUnitDecl`.
