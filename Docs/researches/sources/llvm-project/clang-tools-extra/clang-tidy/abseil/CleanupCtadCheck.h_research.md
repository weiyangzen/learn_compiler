# Research: sources/llvm-project/clang-tools-extra/clang-tidy/abseil/CleanupCtadCheck.h

## Purpose
`CleanupCtadCheck.h` declares the Abseil check that rewrites `absl::MakeCleanup` initialization to `absl::Cleanup` CTAD form.

## Important APIs/Data Structures
The main type is `CleanupCtadCheck`, deriving from `utils::TransformerClangTidyCheck`. It declares the standard constructor and overrides `isLanguageVersionSupported()` to require `LangOpts.CPlusPlus17`.

## Control Flow
The framework constructs the check through a factory, the language gate prevents matcher registration before C++17, and the implementation supplies the transformer rewrite rule.

## Dependencies
It depends on the clang-tidy transformer utility base class and clang language options via inherited APIs.

## Integration Points
It integrates with `AbseilTidyModule.cpp` under the `abseil-cleanup-ctad` check name.

## Risks
The check is unavailable in older C++ modes even if enabled. Constructor behavior comes from the implementation file and must match the factory signature.

## Test/Build Signals
Build signals are successful derivation from `TransformerClangTidyCheck`. Runtime signals include the check appearing in Abseil module registration and only running under C++17 or later.

