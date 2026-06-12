# Research: sources/llvm-project/clang-tools-extra/clang-tidy/portability/TemplateVirtualMemberFunctionCheck.cpp

## Purpose
This implementation detects virtual member function templates, a construct that is not valid C++. It belongs to the `portability` clang-tidy area and participates in the normal ClangTidyCheck matcher/diagnostic lifecycle. The file is 45 lines long in this checkout.

## Important APIs/data structures
- includes `"TemplateVirtualMemberFunctionCheck.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`
- defines methods: `TemplateVirtualMemberFunctionCheck::registerMatchers`, `TemplateVirtualMemberFunctionCheck::check`
- diagnostic: "template instantiated here"
- defines local AST matcher helpers with `AST_MATCHER`/`AST_MATCHER_P` macros.

## Control flow
- registers matcher: cxxMethodDecl(isVirtual(), ofClass(classTemplateSpecializationDecl( unless(isExplicitTemplateSpecialization())) .bind("specialization")), unless(isUsed()), unless(isPure()), unless(cxxDestructorDecl(isDefaulted()))) .bind("method"), this)
- runs during AST matcher registration and binds matched nodes for `check` callbacks.
- the `check` path retrieves bound AST nodes, validates source locations and types, then emits diagnostics and optional fix-its.

## Dependencies
- source-level include dependency `"TemplateVirtualMemberFunctionCheck.h"`
- source-level include dependency `"clang/ASTMatchers/ASTMatchFinder.h"`
- depends on Clang AST matcher APIs for pattern detection.

## Integration points
- paired header declares `TemplateVirtualMemberFunctionCheck` for module registration and external construction by clang-tidy factories.

## Risks
- main risk is drift between the declaration/build glue and the paired implementation or module registration.

## Test/build signals
- this research was limited to `sources/llvm-project/clang-tools-extra/clang-tidy/portability/TemplateVirtualMemberFunctionCheck.cpp` and did not inspect external tests or unlisted project files.
- implementation build signal is compile/link success through its module target plus clang-tidy runtime behavior when the registered check is enabled.
- diagnostic strings and fix-it paths should be covered by clang-tidy style regression tests, though those tests are outside the listed source set.
