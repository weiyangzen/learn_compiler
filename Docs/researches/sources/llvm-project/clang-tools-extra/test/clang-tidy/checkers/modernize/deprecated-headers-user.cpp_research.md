# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/deprecated-headers-user.cpp

## Purpose
This test verifies that `modernize-deprecated-headers` does not rewrite a user-provided quoted header that shadows a deprecated C header name, while still warning for the system C header.

## Important APIs/Data Structures
- `%check_clang_tidy -std=c++11-or-later` runs with `-iquote%S/Inputs/deprecated-headers/user` before `-isystem%S/Inputs/deprecated-headers`.
- `#include "assert.h"` resolves to a user header and should not warn.
- `#include <assert.h>` resolves through the system fixture and should be rewritten to `<cassert>`.
- `USER_ASSERT_H` confirms the user header was included.

## Control Flow
The preprocessor first includes the quoted user header, then the angle system header. The check must use header classification and include kind to decide whether the deprecated-header map applies.

## Dependencies
The test depends on `Inputs/deprecated-headers/user/assert.h` and the system fixture directory. It uses clang include path ordering through `-iquote` and `-isystem`.

## Integration Points
This integrates the check with header search semantics and source classification. It protects local compatibility headers from being rewritten merely because they share a standard C header basename.

## Risks
If basename matching ignores header origin, the check could rewrite user headers incorrectly. Conversely, over-suppressing by quote spelling could miss real deprecated system includes.

## Test/Build Signals
The RUN line expects one warning and fix for the angle include only. The final variable assignment is a compile signal that the user header remains active.
