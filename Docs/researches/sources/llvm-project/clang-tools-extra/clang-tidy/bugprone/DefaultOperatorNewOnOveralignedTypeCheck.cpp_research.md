# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/DefaultOperatorNewOnOveralignedTypeCheck.cpp

Purpose
- Implements `bugprone-default-operator-new-on-overaligned-type`, warning before C++17 when default `operator new` may under-align an over-aligned allocation.

Important APIs/data structures
- Matches non-placement `cxxNewExpr` and inspects allocated type, tag declaration completeness, required alignment, target default new alignment, and selected allocation function.

Control flow
- `check()` skips dependent/incomplete/unannotated types, compares specified alignment with `TargetInfo::getNewAlign()`, and diagnoses implicit/default allocation functions.

Dependencies
- Depends on ASTContext, TargetInfo, ASTMatchers, CXX new-expression APIs.

Integration points
- Registered as `bugprone-default-operator-new-on-overaligned-type`; header disables it in C++17 and later.

Risks
- Alignment units are bits internally and converted by char width; incomplete/dependent types are ignored; custom operator new detection depends on `getOperatorNew()->isImplicit()`.

Test/build signals
- Tests should cover C++14 vs C++17, alignas types, placement new, custom operator new, incomplete/dependent types, and target alignment differences.
