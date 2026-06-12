# Research: sources/llvm-project/libcxx/test/tools/clang_tidy_checks/internal_ftm_use.cpp

## Purpose
Implements a preprocessor clang-tidy check that rejects using most _LIBCPP_HAS_* internal feature-test macros with defined/#ifdef-style checks.

## Important APIs/Data Structures
internal_ftm_use_callbacks, valid_macros allowlist, Defined/Ifdef/Elifdef/Ifndef/Elifndef callbacks, check_macro.

## Control Flow
registerPPCallbacks installs callbacks. Each callback extracts the macro name and diagnoses _LIBCPP_HAS_* macros not in the allowlist because they are expected to be used with #if numeric checks.

## Dependencies
Depends on Clang Lexer/PPCallbacks/Preprocessor APIs, C++20 ranges/find, and internal_ftm_use.hpp.

## Integration Points
Registered as libcpp-internal-ftms in the clang-tidy module and run against libc++ headers.

## Risks
Allowlist drift can flag intentional public/testing macros. It only observes defined-style use, not all possible macro misuse.

## Test/Build Signals
Signals are clang-tidy preprocessor diagnostics during lint tests.
