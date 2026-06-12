# Research: sources/llvm-project/libcxx/test/tools/clang_tidy_checks/proper_version_checks.cpp

## Purpose
Implements a preprocessor clang-tidy check for libc++ C++ version gating style.

## Important APIs/Data Structures
proper_version_checks_callbacks, If/Elif callbacks, check_condition, proper_version_checks::registerPPCallbacks.

## Control Flow
The callback reads #if/#elif condition source text outside the main file and diagnoses __cplusplus use, _LIBCPP_STD_VER > previous-version style, _LIBCPP_STD_VER >= 11, and invalid _LIBCPP_STD_VER values, with one frozen C++03 exception.

## Dependencies
Depends on Clang Lexer/PPCallbacks/Preprocessor APIs, C++20 ranges/array usage, and proper_version_checks.hpp.

## Integration Points
Registered as libcpp-cpp-version-check and used to enforce libc++ header preprocessor conventions.

## Risks
String-based condition matching is sensitive to formatting and macro expression spelling. It intentionally ignores the main file.

## Test/Build Signals
Expected clang-tidy diagnostics are the signal; build also validates PPCallbacks API compatibility.
