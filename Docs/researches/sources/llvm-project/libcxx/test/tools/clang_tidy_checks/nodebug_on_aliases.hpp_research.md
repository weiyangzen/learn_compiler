# Research: sources/llvm-project/libcxx/test/tools/clang_tidy_checks/nodebug_on_aliases.hpp

## Purpose
Declares the nodebug_on_aliases clang-tidy check.

## Important APIs/Data Structures
class libcpp::nodebug_on_aliases.

## Control Flow
Declaration-only; implementation registers type alias matchers and diagnostics.

## Dependencies
Depends on clang-tidy/ClangTidyCheck.h.

## Integration Points
Included by implementation and module registry.

## Risks
API mismatch with implementation breaks plugin compilation.

## Test/Build Signals
Plugin compilation and check registration are the signals.
