# Research: sources/llvm-project/libcxx/test/tools/clang_tidy_checks/robust_against_adl.hpp

## Purpose
Declares the ADL robustness clang-tidy check.

## Important APIs/Data Structures
class libcpp::robust_against_adl_check.

## Control Flow
Header only declares constructor, matcher registration, and check overrides.

## Dependencies
Depends on clang-tidy/ClangTidyCheck.h.

## Integration Points
Included by robust_against_adl.cpp and libcpp_module.cpp.

## Risks
Class name must match module registration, which uses robust_against_adl_check rather than the file stem.

## Test/Build Signals
Plugin compilation and check registration are the signals.
