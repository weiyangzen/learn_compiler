# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/identifier-naming-hungarian-notation-c-language.c

## Purpose
This C-language clang-tidy test exercises `readability-identifier-naming` Hungarian notation support under the `hungarian-notation1` config. It mirrors the C++ Hungarian coverage where possible while using C constructs, C null spelling, `_Bool` compatibility helpers, structs, unions, arrays, typedefs, and C string types.

## Important APIs/Data Structures
The file imports `identifier-naming-standard-types.h` for fixed-width aliases and Windows-style typedefs such as `DWORD`, `BYTE`, `HANDLE`, and `wchar_t`. Test declarations cover global constants, pointers, local variables, struct fields, unions, C strings, wide strings, arrays, function pointers, void pointers, standard integer typedefs, and enum constants.

## Control Flow
Runtime control flow is minimal and exists only in small helper functions such as `Func1` and `MyFunc2`. The real test flow is type classification: the checker derives prefixes from constness, pointer depth, arrays, character strings, typedef names, and C-specific declarations, then validates diagnostics and fix-its.

## Dependencies
Dependencies are `%check_clang_tidy`, the `hungarian-notation1/.clang-tidy` input config, and the local standard-types header. The test passes `-I %S` so the header resolves from the test directory.

## Integration Points
It integrates C parsing with the C++-implemented clang-tidy checker and validates shared naming logic across language modes.

## Risks
Hungarian prefix inference is sensitive to typedef canonicalization, pointer and array handling, and C versus C++ spelling differences such as `NULL`. Regressions can produce subtly wrong prefixes.

## Test/Build Signals
The single `RUN:` line invokes `%check_clang_tidy` on the C file. `CHECK-MESSAGES` and `CHECK-FIXES` lines verify diagnostics and rewritten identifiers.
