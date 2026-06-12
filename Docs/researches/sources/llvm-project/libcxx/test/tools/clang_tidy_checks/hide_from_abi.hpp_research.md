# Research: sources/llvm-project/libcxx/test/tools/clang_tidy_checks/hide_from_abi.hpp

## Purpose
Declares the hide_from_abi clang-tidy check.

## Important APIs/Data Structures
class libcpp::hide_from_abi with constructor, registerMatchers, and check overrides.

## Control Flow
Declaration-only header; implementation provides matching and diagnostics.

## Dependencies
Depends on clang-tidy/ClangTidyCheck.h.

## Integration Points
Included by hide_from_abi.cpp and libcpp_module.cpp.

## Risks
Must remain consistent with implementation and registered check name.

## Test/Build Signals
Plugin compilation is the signal.
