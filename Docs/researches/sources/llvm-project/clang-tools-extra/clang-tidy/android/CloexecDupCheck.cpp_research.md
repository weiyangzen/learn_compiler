# Research: sources/llvm-project/clang-tools-extra/clang-tidy/android/CloexecDupCheck.cpp

## Purpose
replaces `dup` with `fcntl(..., F_DUPFD_CLOEXEC)`.

## Important APIs/Data Structures
- `CloexecDupCheck::registerMatchers`
- `CloexecDupCheck::check`

Matched names and API spellings:
- `dup`

## Control Flow
The check registers AST matchers for the target pattern, binds key AST nodes by name, and receives each match in `check()`. The callback verifies semantic and source-location guards, constructs diagnostics, and attaches fix-it edits where the source range is safe.

## Dependencies
Direct includes: `"CloexecDupCheck.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`. Matched API spellings include `dup`.

## Integration Points
Compiled into the `android` clang-tidy module, registered by that module, and exercised by clang-tidy through the standard check lifecycle.

## Risks
source-text reconstruction can be fragile around comments, unusual tokens, and macro spellings.

## Test/Build Signals
Build signal: the owning module compiles and the check class links through its factory registration. Test signal: a lit test invoking `android-cloexec-dup` should cover positive matches, negative matches, and diagnostic wording.
