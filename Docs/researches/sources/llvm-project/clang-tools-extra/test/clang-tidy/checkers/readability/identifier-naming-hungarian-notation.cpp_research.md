# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/identifier-naming-hungarian-notation.cpp

## Purpose
This is the broad C++ Hungarian notation test for `readability-identifier-naming` using `hungarian-notation1/.clang-tidy`. It validates type-derived prefixes, naming cases, and fix-it behavior across a large set of C++ declaration forms.

## Important APIs/Data Structures
The file includes `identifier-naming-standard-types.h` and declares classes `CMyClass1` through `CMyClass4`, structs, unions, globals, local variables, static members, methods, parameters, arrays, strings, references, function pointers, typedefs, enums, scoped enums, and sentinel identifiers for each case style.

## Control Flow
The code is organized into themed sections: check-option cases, C strings, Windows data types, arrays, pointers, references, canonical type prefixes, class/abstract class rules, and case-style validation. Runtime execution is not important; declaration traversal by clang-tidy is.

## Dependencies
It depends on `%check_clang_tidy`, the `hungarian-notation1` config file, and the standard-types header. The test compiles as C++ and uses `nullptr`, references, classes, and scoped enums.

## Integration Points
This file is a comprehensive integration point for identifier classification, type canonicalization, Hungarian prefix synthesis, and fix-it rewriting in the readability checker.

## Risks
Large fixture breadth means a single semantic change can affect many lines. Risk areas include pointer-to-const versus const-pointer distinction, typedef aliases, string-array recognition, reference handling, enum special cases, and generated prefix ordering.

## Test/Build Signals
The `RUN:` command runs clang-tidy with the external config. The numerous `CHECK-MESSAGES` and `CHECK-FIXES` assertions verify diagnostics and exact rewritten names.
