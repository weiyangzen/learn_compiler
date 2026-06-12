# Research: sources/llvm-project/libcxx/test/tools/clang_tidy_checks/proper_version_checks.hpp

## Purpose
Declares the proper_version_checks clang-tidy preprocessor check.

## Important APIs/Data Structures
class libcpp::proper_version_checks with registerPPCallbacks override.

## Control Flow
No implementation flow in the header.

## Dependencies
Depends on clang-tidy/ClangTidyCheck.h.

## Integration Points
Included by proper_version_checks.cpp and libcpp_module.cpp.

## Risks
Must stay in sync with clang-tidy callback signatures.

## Test/Build Signals
Plugin compilation is the signal.
