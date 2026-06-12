# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/identifier-naming-hungarian-notation-cfgfile.cpp

## Purpose
This clang-tidy test validates Hungarian notation when the naming policy is loaded from `Inputs/identifier-naming/hungarian-notation2/.clang-tidy`. It checks that a config-file-driven custom prefix scheme, including a `my` prefix family, is applied consistently across many identifier kinds.

## Important APIs/Data Structures
Fixtures include classes `CMyClass1` through `CMyClass4`, globals, local variables, methods, parameters, pointers, references, arrays, string and wide-string data, Windows-style typedefs from `identifier-naming-standard-types.h`, typedefs, enums, and naming-case sentinel variables.

## Control Flow
Most code is declarative. Small functions and class methods provide scopes for local variables and parameters. The checker's effective flow is classification by declaration kind, type, access level, pointer/reference shape, constness, and configured case style, followed by fix-it application.

## Dependencies
The file depends on `%check_clang_tidy`, the external `.clang-tidy` config, and the standard-types fixture header. It passes `-I %S` to locate the header.

## Integration Points
It is a high-coverage integration test for configuration-file loading, type-derived Hungarian prefixes, and identifier rewrite behavior in C++ mode.

## Risks
Because this file covers many prefix combinations, it is prone to noisy churn if the config semantics change. A change in typedef canonicalization, access classification, or pointer qualification can break many expected fix-its at once.

## Test/Build Signals
The `RUN:` command loads the config file and runs `readability-identifier-naming`. FileCheck diagnostics and replacements are the authoritative signals.
