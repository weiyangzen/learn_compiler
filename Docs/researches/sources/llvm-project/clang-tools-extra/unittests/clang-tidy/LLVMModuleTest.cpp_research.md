# Research: sources/llvm-project/clang-tools-extra/unittests/clang-tidy/LLVMModuleTest.cpp

## Purpose
This file tests LLVM-style clang-tidy checks, mainly `LLVMHeaderGuardCheck` and `IncludeOrderCheck`. It validates preferred header guard names, missing guard insertion, guarded-area diagnostics, `#endif` comments, pragma-once behavior, and include-order treatment for gtest headers.

## Important APIs/data structures
- `runCheck<T>` wraps `test::runCheckOnCode` for header-mode parsing and verifies optional warning text.
- `runHeaderGuardCheck`, `runIncludeOrderCheck`, and `runHeaderGuardCheckWithEndif` provide focused entry points.
- `WithEndifComment` subclasses `LLVMHeaderGuardCheck` and overrides `shouldSuggestEndifComment` to force comment generation.
- Additional include file paths are passed as a `std::map<StringRef, StringRef>` for include-order tests.

## Control flow
- Header-guard tests run snippets under synthetic filenames, then compare rewritten guards and expected diagnostics.
- The tests cover path-derived macro names for LLVM, clang-c, clang tools extra, and lib directories.
- Existing comments are repaired when wrong, preserved when acceptable, and optionally synthesized by the subclass override.
- Include-order tests create virtual include files and validate whether a warning is produced for gtest include placement.

## Dependencies
- Depends on `llvm/HeaderGuardCheck.h`, `llvm/IncludeOrderCheck.h`, clang-tidy options/test harnesses, LLVM `StringRef`/`ArrayRef`, and GoogleTest.
- Assumes header-mode parsing via `-xc++-header`.

## Integration points
- Exercises LLVM module checks through the generic clang-tidy unit harness.
- Encodes filename-to-guard conventions used by LLVM source layout, making it a contract between check implementation and repository naming.

## Risks
- The expected guard macro names are coupled to path normalization rules and LLVM layout conventions.
- Warning-message strings are compared exactly through `runCheck`, so diagnostic wording changes break tests.
- `#endif` comment behavior has both default and override paths; changes need both paths updated.

## Test/build signals
- Build signal: unit target must link the LLVM clang-tidy checks.
- Runtime signal: exact transformed header text and optional diagnostic message checks pass, including the include-order gtest cases.
