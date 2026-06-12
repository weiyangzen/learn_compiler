# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-equals-default.cpp

## Purpose
This is the broad baseline regression test for `modernize-use-equals-default` on default constructors and destructors.

## Important APIs/Data Structures
Fixtures include out-of-line and in-line classes (`OL`, `IL`), negative cases with side effects or member initializers, classes with comments, access specifiers, `explicit`, `virtual`, nested classes, templates, explicit instantiations, implicit defaulting, deleted members, and macro-dependent code.

## Control Flow
The single `%check_clang_tidy` run uses default check settings with delayed template parsing disabled and exceptions enabled. The file alternates candidate definitions with `CHECK-MESSAGES` and `CHECK-FIXES`, while negative cases use unchanged fix checks.

## Dependencies
It depends on clang-tidy's testing helper, FileCheck, and Clang AST classification of trivial default constructors/destructors. No standard headers are included.

## Integration Points
The file is central to the check's integration with special member analysis, source rewriting, template handling, comment preservation, access control, and macro safety.

## Risks
Important risks include rewriting non-trivial bodies, mishandling comments or semicolons, changing observable initialization, producing duplicate template diagnostics, or failing to recognize out-of-line definitions.

## Test/Build Signals
Passing is indicated by all expected warnings, exact `= default` rewrites, and preserved negative examples for non-empty bodies, unions, deleted members, and preprocessor-dependent constructs.
