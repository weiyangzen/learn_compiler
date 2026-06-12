# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/UnintendedCharOstreamOutputCheck.cpp

## Purpose
Implements diagnostics for streaming signed or unsigned char values to character streams when numeric output was likely intended.

## Important APIs/data structures
Defines type matchers `isNumericChar` and `isChar`, options `AllowedTypes` and `CastTypeName`, and emits `static_cast` fix-its.

## Control flow
The matcher finds `operator<<` calls on `std::basic_ostream<char, Traits>` or derived types with signed/unsigned char RHS, excluding explicitly allowed decl refs or casts. `check()` chooses `int` or `unsigned int` unless overridden and replaces the RHS expression with a cast.

## Dependencies
Uses clang AST type APIs, AST matchers, tidy matcher utilities, option list parsing, diagnostics, and tooling fix-it text extraction.

## Integration points
Implements `UnintendedCharOstreamOutputCheck.h`; module registration is outside this listed subset.

## Risks
Fix-it text depends on source extraction and may be suppressed or awkward around macros; allowed type matching is name-based and configurable.

## Test/build signals
Tests should cover signed/unsigned/plain char, explicit casts, allowed typedefs, derived streams, macro expressions, and `CastTypeName`.
