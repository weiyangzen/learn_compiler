# Research: sources/llvm-project/libcxx/test/tools/clang_tidy_checks/uglify_attributes.hpp

## Purpose
Declares the uglify_attributes clang-tidy check.

## Important APIs/Data Structures
class libcpp::uglify_attributes.

## Control Flow
Header contains only the clang-tidy check interface.

## Dependencies
Depends on clang-tidy/ClangTidyCheck.h.

## Integration Points
Included by uglify_attributes.cpp and libcpp_module.cpp.

## Risks
Must remain synchronized with implementation and module registration.

## Test/Build Signals
Plugin compilation is the signal.
