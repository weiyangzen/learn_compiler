# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/identifier-naming-hungarian-notation-lower-case-prefix.cpp

## Purpose
This test verifies Hungarian notation behavior for a lower-case or underscore-separated prefix style from `hungarian-notation3/.clang-tidy`. It is structurally similar to the main Hungarian C++ test but expects names such as `C_MyClass` and type prefixes like `i_`.

## Important APIs/Data Structures
The file uses classes, struct fields, globals, local variables, parameters, static members, strings, wide strings, arrays, void pointers, function pointers, references, typedefs, enums, and Windows-style aliases from `identifier-naming-standard-types.h`.

## Control Flow
Executable flow is incidental. The test's logic is a sequence of declarations that force the checker through specific classification paths: class/member/access categories, pointer and const combinations, array/string recognition, reference handling, and case-style sentinels.

## Dependencies
It depends on `%check_clang_tidy`, the `hungarian-notation3` configuration file, and the local standard type fixture. Include resolution is provided by `-I %S`.

## Integration Points
The file integrates option parsing from an external config with the checker's Hungarian prefix generator. It complements the other Hungarian tests by confirming that prefix spelling policy is configurable, not hard-coded.

## Risks
Lower-case prefixes containing underscores can expose separator bugs, double-prefixing, and failed word splitting. Changes in style normalization may accidentally convert expected `i_`-style prefixes into the other Hungarian forms.

## Test/Build Signals
The `RUN:` line invokes `%check_clang_tidy` with the config file. Expected warnings and fix-its provide the validation signal.
