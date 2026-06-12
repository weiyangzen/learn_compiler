# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/RedundantMemberInitCheck.h

## Purpose
Declares the C++ check that removes unnecessary default-constructor member and base initializers.

## Important APIs/Data Structures
The class derives from `ClangTidyCheck`, supports C++ only, overrides option storage, matcher registration, checking, and requests `TK_IgnoreUnlessSpelledInSource`. It stores `IgnoreBaseInCopyConstructors` and `IgnoreMacros`.

## Control Flow
The constructor reads local/global macro configuration and copy-constructor behavior. The `.cpp` registers constructor and field matchers.

## Dependencies
Depends on `../ClangTidyCheck.h`.

## Integration Points
Implemented in `RedundantMemberInitCheck.cpp` and registered as `readability-redundant-member-init`.

## Risks
The two boolean options are mutable fields rather than `const`, but are only initialized and stored in normal operation.

## Test/Build Signals
Build verifies language gate and option serialization. Behavioral tests should focus on macro and copy-constructor option combinations.
