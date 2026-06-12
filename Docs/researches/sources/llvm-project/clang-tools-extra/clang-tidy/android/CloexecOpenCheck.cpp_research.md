# Research: sources/llvm-project/clang-tools-extra/clang-tidy/android/CloexecOpenCheck.cpp

## Purpose
adds `O_CLOEXEC` to `open`, `open64`, or `openat` flags.

## Important APIs/Data Structures
- `CloexecOpenCheck::registerMatchers`
- `CloexecOpenCheck::check`

Matched names and API spellings:
- `open`
- `openat`

## Control Flow
The check registers AST matchers for the target pattern, binds key AST nodes by name, and receives each match in `check()`. The callback verifies semantic and source-location guards, constructs diagnostics, and attaches fix-it edits where the source range is safe.

## Dependencies
Direct includes: `"CloexecOpenCheck.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`. Matched API spellings include `open`, `openat`.

## Integration Points
Compiled into the `android` clang-tidy module, registered by that module, and exercised by clang-tidy through the standard check lifecycle.

## Risks
macro expansions can make source ranges invalid or unsafe for automatic fixes.

## Test/Build Signals
Build signal: the owning module compiles and the check class links through its factory registration. Test signal: a lit test invoking `android-cloexec-open` should cover positive matches, negative matches, and diagnostic wording.
