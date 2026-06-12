# Research: sources/llvm-project/clang-tools-extra/clang-tidy/android/CloexecCreatCheck.cpp

## Purpose
replaces `creat` with `open(..., O_CLOEXEC, ...)`.

## Important APIs/Data Structures
- `CloexecCreatCheck::registerMatchers`
- `CloexecCreatCheck::check`

Matched names and API spellings:
- `mode_t`
- `creat`

## Control Flow
The check registers AST matchers for the target pattern, binds key AST nodes by name, and receives each match in `check()`. The callback verifies semantic and source-location guards, constructs diagnostics, and attaches fix-it edits where the source range is safe.

## Dependencies
Direct includes: `"CloexecCreatCheck.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`. Matched API spellings include `mode_t`, `creat`.

## Integration Points
Compiled into the `android` clang-tidy module, registered by that module, and exercised by clang-tidy through the standard check lifecycle.

## Risks
source-text reconstruction can be fragile around comments, unusual tokens, and macro spellings.

## Test/Build Signals
Build signal: the owning module compiles and the check class links through its factory registration. Test signal: a lit test invoking `android-cloexec-creat` should cover positive matches, negative matches, and diagnostic wording.
