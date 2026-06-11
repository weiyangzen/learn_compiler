# Research: sources/llvm-project/clang/include/clang/Basic/DiagnosticAST.h

Source group: `group-004787-1c488073c011`
Grouped report: `Docs/researches/groups/group-004787-1c488073c011_research.md`

## `sources/llvm-project/clang/include/clang/Basic/DiagnosticAST.h`
Thin convenience header for the AST diagnostic component. It includes `Diagnostic.h` plus the generated `DiagnosticASTInterface.inc`, giving users typed access to AST-specific diagnostics without pulling in the full diagnostic definition machinery directly. Integration depends on the `clang_diag_gen(AST)` targets in `CMakeLists.txt`. Risk is minimal; the main study point is that most component-specific diagnostic headers are just wrappers over generated `.inc` interfaces.
