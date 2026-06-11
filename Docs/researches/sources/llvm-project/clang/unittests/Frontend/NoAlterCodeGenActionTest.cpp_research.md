# Research: sources/llvm-project/clang/unittests/Frontend/NoAlterCodeGenActionTest.cpp

Source group: `group-006124-103b92240206`
Grouped report: `Docs/researches/groups/group-006124-103b92240206_research.md`

## `sources/llvm-project/clang/unittests/Frontend/NoAlterCodeGenActionTest.cpp`
- Purpose: ensures code generation actions do not mutate AST nodes, specifically coroutine return statements.
- Important symbols: `ASTChecker` visitor verifies every `ReturnStmt` retains a return value; `TestCodeGenAction` multiplexes AST checking with `EmitLLVMOnlyAction`.
- Dependencies: Clang codegen (`BackendUtil`, `CodeGenAction`), `MultiplexConsumer`, tooling helper `runToolOnCodeWithArgs`, coroutine-heavy C++20 source string.
- Integration role: regression test for codegen passes that might rewrite or null out AST subtrees while lowering.
- Risks/study notes: the embedded coroutine support model is hand-written and long because the test avoids depending on standard library headers.
