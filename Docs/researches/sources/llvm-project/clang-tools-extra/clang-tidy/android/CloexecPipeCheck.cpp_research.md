# Research: sources/llvm-project/clang-tools-extra/clang-tidy/android/CloexecPipeCheck.cpp

## Purpose
replaces `pipe` with `pipe2(..., O_CLOEXEC)`.

## Important APIs/Data Structures
- `CloexecPipeCheck::registerMatchers`
- `CloexecPipeCheck::check`

Matched names and API spellings:
- `pipe`

## Control Flow
The check registers AST matchers for the target pattern, binds key AST nodes by name, and receives each match in `check()`. The callback verifies semantic and source-location guards, constructs diagnostics, and attaches fix-it edits where the source range is safe.

## Dependencies
Direct includes: `"CloexecPipeCheck.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`. Matched API spellings include `pipe`.

## Integration Points
Compiled into the `android` clang-tidy module, registered by that module, and exercised by clang-tidy through the standard check lifecycle.

## Risks
source-text reconstruction can be fragile around comments, unusual tokens, and macro spellings.

## Test/Build Signals
Build signal: the owning module compiles and the check class links through its factory registration. Test signal: a lit test invoking `android-cloexec-pipe` should cover positive matches, negative matches, and diagnostic wording.
