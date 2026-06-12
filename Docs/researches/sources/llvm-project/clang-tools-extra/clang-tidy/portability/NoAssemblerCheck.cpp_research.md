# Research: sources/llvm-project/clang-tools-extra/clang-tidy/portability/NoAssemblerCheck.cpp

## Purpose
This implementation detects inline assembler constructs that reduce portability. It belongs to the `portability` clang-tidy area and participates in the normal ClangTidyCheck matcher/diagnostic lifecycle. The file is 37 lines long in this checkout.

## Important APIs/data structures
- includes `"NoAssemblerCheck.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`
- defines methods: `NoAssemblerCheck::registerMatchers`, `NoAssemblerCheck::check`
- diagnostic: "do not use inline assembler in safety-critical code"

## Control flow
- registers matcher: asmStmt().bind("asm-stmt"), this)
- registers matcher: fileScopeAsmDecl().bind("asm-file-scope"), this)
- registers matcher: varDecl(hasAttr(attr::AsmLabel)).bind("asm-var"), this)
- runs during AST matcher registration and binds matched nodes for `check` callbacks.
- the `check` path retrieves bound AST nodes, validates source locations and types, then emits diagnostics and optional fix-its.

## Dependencies
- source-level include dependency `"NoAssemblerCheck.h"`
- source-level include dependency `"clang/ASTMatchers/ASTMatchFinder.h"`
- depends on Clang AST matcher APIs for pattern detection.

## Integration points
- paired header declares `NoAssemblerCheck` for module registration and external construction by clang-tidy factories.

## Risks
- main risk is drift between the declaration/build glue and the paired implementation or module registration.

## Test/build signals
- this research was limited to `sources/llvm-project/clang-tools-extra/clang-tidy/portability/NoAssemblerCheck.cpp` and did not inspect external tests or unlisted project files.
- implementation build signal is compile/link success through its module target plus clang-tidy runtime behavior when the registered check is enabled.
- diagnostic strings and fix-it paths should be covered by clang-tidy style regression tests, though those tests are outside the listed source set.
