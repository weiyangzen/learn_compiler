# Research: sources/llvm-project/libcxx/test/tools/clang_tidy_checks/robust_against_operator_ampersand.hpp

## Purpose
Declares the dependent operator& robustness clang-tidy check.

## Important APIs/Data Structures
class libcpp::robust_against_operator_ampersand.

## Control Flow
Declaration-only; implementation supplies matcher and fix-it behavior.

## Dependencies
Depends on clang-tidy/ClangTidyCheck.h.

## Integration Points
Included by implementation and module registry.

## Risks
Signature drift breaks plugin build or registration.

## Test/Build Signals
Plugin build and check discovery are signals.
