# Research: sources/llvm-project/libcxx/test/tools/clang_tidy_checks/internal_ftm_use.hpp

## Purpose
Declares the internal_ftm_use clang-tidy preprocessor check.

## Important APIs/Data Structures
class libcpp::internal_ftm_use with constructor and registerPPCallbacks override.

## Control Flow
No local flow; implementation installs PPCallbacks.

## Dependencies
Depends on clang-tidy/ClangTidyCheck.h.

## Integration Points
Included by internal_ftm_use.cpp and libcpp_module.cpp.

## Risks
Signature must track clang-tidy API changes such as module_expander parameter names/types.

## Test/Build Signals
Plugin build is the signal.
