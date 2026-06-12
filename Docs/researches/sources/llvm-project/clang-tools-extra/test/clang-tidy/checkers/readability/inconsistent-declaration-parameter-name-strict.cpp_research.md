# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/inconsistent-declaration-parameter-name-strict.cpp

## Purpose
This compact test verifies strict mode for `readability-inconsistent-declaration-parameter-name`. In strict mode, parameter names with only prefix or suffix differences are treated as inconsistent.

## Important APIs/Data Structures
The fixture is a sequence of declarations for `inconsistentFunction` with parameters `(a, b, c)`, `(prefixA, b, cSuffix)`, another matching `(a, b, c)`, and a declaration with all parameter names commented out.

## Control Flow
There is no executable control flow. The checker groups declarations for the same function and compares visible parameter names under strict matching rules.

## Dependencies
The file depends on `%check_clang_tidy` and inline configuration setting `Strict: true`.

## Integration Points
It integrates the checker's declaration equivalence logic with its strict parameter-name comparison mode.

## Risks
Strict mode must still ignore absent/commented parameter names while flagging visible prefix/suffix variations. A regression could either duplicate warnings or allow names that strict mode is designed to catch.

## Test/Build Signals
The expected warning on the first declaration, note on the inconsistent declaration, and note listing differing parameters are the validation signal.
