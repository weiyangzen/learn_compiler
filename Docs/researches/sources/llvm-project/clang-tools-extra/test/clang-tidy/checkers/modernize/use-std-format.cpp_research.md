# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-std-format.cpp

## Purpose
This is the broad baseline test for `modernize-use-std-format`, migrating Abseil `StrFormat` calls to `std::format`.

## Important APIs/Data Structures
The file declares `absl::StrFormat`, an `iterator<T>` helper, enum `E`, integer format macros from `<inttypes.h>`, and many functions covering simple strings, integer conversions, field width/precision, `c_str()` removal, macros, command-line macros, and strict-mode casts.

## Control Flow
The test runs twice in C++20-or-later mode with `StrictMode` true and false. It checks insertion of `<format>`, conversion of printf-style format strings to `{}` syntax, argument reordering for dynamic width/precision, and diagnostics for unreplaceable format macros.

## Dependencies
It depends on `<string>`, `<inttypes.h>`, configured command-line macros, Abseil-like function declarations, the shared format converter, and clang-tidy/FileCheck suffix handling.

## Integration Points
The file integrates name matching for `absl::StrFormat`, format-string parsing, macro-origin analysis, include insertion, strict conversion policy, and safe handling of calls inside wrapper macros.

## Risks
Risks include changing format semantics, mishandling positional width/precision arguments, dropping required casts in strict mode, rewriting unreplaceable macro-composed format strings, or removing trailing newlines incorrectly.

## Test/Build Signals
Passing requires expected `std::format` fixes, `<format>` insertion, strict/non-strict suffix differences, and warnings without fixes for unreplaceable macros.
