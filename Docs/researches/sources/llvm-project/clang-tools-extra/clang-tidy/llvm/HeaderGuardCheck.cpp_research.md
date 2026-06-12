# Research: sources/llvm-project/clang-tools-extra/clang-tidy/llvm/HeaderGuardCheck.cpp

## Purpose
Implements LLVM-style header guard name generation on top of the shared clang-tidy header-guard utility.

## Important APIs/Data Structures
The main API is `LLVMHeaderGuardCheck::getHeaderGuard`. It uses absolute path normalization, LLVM path helpers, string replacement, and project-specific prefix rules.

## Control Flow
The function converts the filename to an absolute slash-separated path, removes `include/`, adjusts `tools/clang/`, canonicalizes monorepo `/llvm-project/` to `/llvm/`, truncates to the `llvm/` subtree when possible, replaces path punctuation with underscores, adds `LLVM_` for clang paths, rewrites flang to `FORTRAN_`, and returns uppercase text.

## Dependencies
Depends on `clang/Tooling/Tooling.h` for absolute paths, `llvm/Support/Path.h`, and the inherited `utils::HeaderGuardCheck` machinery.

## Integration Points
Registered as `llvm-header-guard`. The shared header guard framework calls this override to compute expected guards and produce diagnostics/fix-its.

## Risks
Path-derived behavior is sensitive to source layout and platform path spelling. Historical compatibility rules for clang, flang, and monorepo paths can conflict with unusual checkout roots.

## Test/Build Signals
Build signal is compilation into the LLVM module. Tests should cover include-tree paths, clang tool paths, monorepo paths, flang paths, dashes/dots, and Windows separators.
