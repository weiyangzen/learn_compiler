# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/magic-numbers-userliteral.cpp

## Purpose
Covers `readability-magic-numbers` behavior for user-defined literals under C++14-or-later, especially the `IgnoreUserDefinedLiterals` option.

## Important APIs/Data Structures
Defines or uses user-defined literal suffixes such as `s` for integer and floating values. FileCheck suffixes compare allowed and ignored configurations.

## Control Flow
One run sets `IgnoreUserDefinedLiterals: false` and expects warnings for UDL spellings such as `3600s`; another run ignores them and checks that those warnings are absent.

## Dependencies
Requires C++14-or-later parsing for user-defined literals and clang-tidy option parsing.

## Integration Points
Extends magic-number coverage from raw numeric tokens into literal operator syntax and configuration-sensitive diagnostics.

## Risks
UDLs combine numeric magnitude with semantic suffixes. Reporting them when configured off, or failing to include the suffix in diagnostics when configured on, would confuse users.

## Test/Build Signals
Passing requires the `UDL-ALLOWED` warnings and the corresponding `UDL-IGNORED-NOT` absence checks.
