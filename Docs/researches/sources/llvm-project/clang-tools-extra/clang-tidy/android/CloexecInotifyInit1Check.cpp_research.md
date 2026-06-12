# Research: sources/llvm-project/clang-tools-extra/clang-tidy/android/CloexecInotifyInit1Check.cpp

## Purpose
adds `IN_CLOEXEC` to `inotify_init1` flags.

## Important APIs/Data Structures
- `CloexecInotifyInit1Check::registerMatchers`
- `CloexecInotifyInit1Check::check`

Matched names and API spellings:
- `inotify_init1`

## Control Flow
The check registers AST matchers for the target pattern, binds key AST nodes by name, and receives each match in `check()`. The callback verifies semantic and source-location guards, constructs diagnostics, and attaches fix-it edits where the source range is safe.

## Dependencies
Direct includes: `"CloexecInotifyInit1Check.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`. Matched API spellings include `inotify_init1`.

## Integration Points
Compiled into the `android` clang-tidy module, registered by that module, and exercised by clang-tidy through the standard check lifecycle.

## Risks
macro expansions can make source ranges invalid or unsafe for automatic fixes.

## Test/Build Signals
Build signal: the owning module compiles and the check class links through its factory registration. Test signal: a lit test invoking `android-cloexec-inotify-init1` should cover positive matches, negative matches, and diagnostic wording.
