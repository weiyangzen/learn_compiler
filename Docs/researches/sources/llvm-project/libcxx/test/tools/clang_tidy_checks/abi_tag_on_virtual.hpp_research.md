# Research: sources/llvm-project/libcxx/test/tools/clang_tidy_checks/abi_tag_on_virtual.hpp

## Purpose
Declares the abi_tag_on_virtual clang-tidy check class.

## Important APIs/Data Structures
class libcpp::abi_tag_on_virtual deriving clang::tidy::ClangTidyCheck.

## Control Flow
No runtime control flow; it declares constructor, registerMatchers, and check overrides implemented in the cpp file.

## Dependencies
Depends on clang-tidy/ClangTidyCheck.h.

## Integration Points
Included by abi_tag_on_virtual.cpp and libcpp_module.cpp for implementation and registration.

## Risks
Header/API drift from the implementation or module registration will break plugin builds.

## Test/Build Signals
Compilation of the plugin is the signal.
