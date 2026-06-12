# Research: sources/llvm-project/clang-tools-extra/clang-tidy/abseil/DurationAdditionCheck.h

## Purpose
`DurationAdditionCheck.h` declares `DurationAdditionCheck`, an Abseil clang-tidy check that checks additions that should be performed in the `absl::Duration` domain instead of mixing numeric time conversions with arithmetic.

## Important APIs/Data Structures
`DurationAdditionCheck` derives from `ClangTidyCheck`, uses the standard `(StringRef Name, ClangTidyContext *Context)` construction pattern, requires C++ through `isLanguageVersionSupported()`, and declares `registerMatchers()` plus `check()` for implementation files to define.

## Control Flow
The clang-tidy module factory constructs the check, the language gate allows it only for C++ translation units, `registerMatchers()` installs AST matchers, and `check()` emits diagnostics/fix-its for bound matches.

## Dependencies
The header depends on `../ClangTidyCheck.h`, Clang language options, and AST matcher types through inherited method signatures.

## Integration Points
It integrates with `AbseilTidyModule.cpp` under its public `abseil-*` check name and, for most duration checks, with `DurationRewriter.cpp` helper functions in the implementation.

## Risks
The header itself contains no matcher details, so behavior depends on the `.cpp` implementation. The constructor signature must remain factory-compatible, and the C++ language gate prevents diagnostics in non-C++ files.

## Test/Build Signals
Build signals are successful registration and instantiation through the Abseil module. Runtime signals are check-specific diagnostics only in C++ mode and successful fix-it generation in implementation tests.

