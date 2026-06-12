# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/ExceptionEscapeCheck.h

Purpose
- Declares the configurable exception-escape check.

Important APIs/data structures
- Defines enum `TreatFunctionsWithoutSpecification` with `None`, `OnlyUndefined`, and `All`.
- Stores raw option strings for function, exception, and swap-function lists; boolean option flags; `llvm::StringSet<>` lookup tables; and `utils::ExceptionAnalyzer Tracer`.
- Overrides language support, `storeOptions()`, `registerMatchers()`, and `check()`.

Control flow
- Constructor initializes all option-derived state in the implementation, including exception analyzer assumptions.
- The check is active only for C++ with exceptions enabled.

Dependencies
- Depends on `ClangTidyCheck.h`.

Integration points
- Included by bugprone module.

Risks
- Option name drift would break user configs, and enum mapping must stay synchronized with `OptionEnumMapping` in the implementation.

Test/build signals
- Build and option/analysis tests validate it.
