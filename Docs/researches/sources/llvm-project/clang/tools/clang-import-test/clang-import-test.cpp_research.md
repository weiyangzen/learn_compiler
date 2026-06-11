# Research: sources/llvm-project/clang/tools/clang-import-test/clang-import-test.cpp

Source group: `group-006098-6c48b4e3bcd9`
Grouped report: `Docs/researches/groups/group-006098-6c48b4e3bcd9_research.md`

## `sources/llvm-project/clang/tools/clang-import-test/clang-import-test.cpp`
Purpose: experimental tool for parsing imported ASTs, optionally through `ExternalASTMerger`, then parsing an expression file against those imports while optionally dumping AST/IR. Important symbols/config: CLI flags (`-expression`, `-import`, `-direct`, `-use-origins`, `-Xcc`, `-x`, `-objc-arc`, `-dump-ast`, `-dump-ir`), `TestDiagnosticConsumer`, `BuildCompilerInstance`, `BuildASTContext`, `CIAndOrigins`, `AddExternalSource`, `BuildIndirect`, `Parse`, and `Forget`. Dependencies/integration: manually assembles `CompilerInstance`, `ASTContext`, preprocessor, codegen consumer, AST dumper, and `ExternalASTMerger`/origin maps to study import behavior. Risks/study notes: this is dense setup code with lots of lifetime coupling; direct vs indirect import paths and origin-aware lookups are the main conceptual split; diagnostics are custom-rendered from raw source locations, which is useful for tracing failures.
