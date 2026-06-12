# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/RedundantStringCStrCheck.h

## Purpose
Declares the C++ check that reports unnecessary calls to `std::string::c_str()`.

## Important APIs/Data Structures
`RedundantStringCStrCheck` derives from `ClangTidyCheck`, supports C++, overrides `registerMatchers` and `check`, and stores `StringParameterFunctions`.

## Control Flow
The constructor configures function names; implementation registers expression matchers and replacement diagnostics.

## Dependencies
Depends on `../ClangTidyCheck.h` and vector/StringRef framework types.

## Integration Points
Implemented by `RedundantStringCStrCheck.cpp` and registered as `readability-redundant-string-cstr`.

## Risks
The header does not expose `storeOptions`; configured function names are consumed by the constructor but option serialization is not implemented in this listed file pair.

## Test/Build Signals
Build should validate C++ language gate and matcher hook. Behavioral tests should include configured function names.
