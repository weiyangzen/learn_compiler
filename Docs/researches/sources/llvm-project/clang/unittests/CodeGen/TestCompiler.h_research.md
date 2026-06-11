# Research: sources/llvm-project/clang/unittests/CodeGen/TestCompiler.h

Source group: `group-006116-e8ecf8755225`
Grouped report: `Docs/researches/groups/group-006116-e8ecf8755225_research.md`

## `sources/llvm-project/clang/unittests/CodeGen/TestCompiler.h`
- Purpose: lightweight test harness that constructs a `CompilerInstance`, target, preprocessor, AST context, and LLVM code generator from an in-memory source buffer.
- Important symbols: `TestCompiler` owns `LLVMContext`, `CompilerInstance`, `CodeGenerator`, emitted `Module *M`, and computed `PtrSize`. `init()` installs an `ASTConsumer` and source buffer; `compile()` parses the TU, extracts the generated module, then asserts there is exactly one defined function containing exactly one basic block.
- Dependencies/integration: uses real Clang frontend pieces (`createDiagnostics`, `createPreprocessor`, `createASTContext`, `CreateLLVMCodeGen`, `ParseAST`) and normalizes the target triple to Linux/unknown vendor/environment.
- Risks/study notes: `compile()` encodes strict structural assumptions, so it only fits tiny fixtures. Pointer-size-dependent tests depend on `PtrSize` derived from the chosen target, not the host process ABI.
