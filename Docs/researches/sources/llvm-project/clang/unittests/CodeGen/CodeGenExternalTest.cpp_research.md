# Research: sources/llvm-project/clang/unittests/CodeGen/CodeGenExternalTest.cpp

Source group: `group-006116-e8ecf8755225`
Grouped report: `Docs/researches/groups/group-006116-e8ecf8755225_research.md`

## `sources/llvm-project/clang/unittests/CodeGen/CodeGenExternalTest.cpp`
- Purpose: exercises Clang codegen as an embeddable library, specifically `CodeGenerator::GetAddrOfGlobal`, `CodeGen::convertTypeForMemory`, and `CodeGen::getLLVMFieldNumber` while the module is still open.
- Important symbols: `MyASTConsumer` wraps a real `CodeGenerator`, forwards all `ASTConsumer` hooks, records `toplevel_decls`, and calls `test_codegen_fns()` from `HandleTranslationUnit` before `Builder->HandleTranslationUnit()` can finalize the module. `TestProgram` defines one struct and one function as the fixture input.
- Dependencies/integration: depends on `TestCompiler.h` for a minimal `CompilerInstance` + `CodeGenerator` harness; uses Clang AST/CodeGen APIs and LLVM IR types directly.
- Risks/study notes: assertions rely on the fixture containing exactly the expected top-level decls and on primitive size lower bounds rather than exact layout, so it validates broad ABI properties but not target-specific packing details. The global `test_codegen_fns_ran` is test-local state.
