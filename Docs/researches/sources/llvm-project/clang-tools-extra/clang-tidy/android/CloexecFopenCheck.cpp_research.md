# Research: sources/llvm-project/clang-tools-extra/clang-tidy/android/CloexecFopenCheck.cpp

## Purpose
adds close-on-exec `e` mode to `fopen` mode strings.

## Important APIs/Data Structures
- `CloexecFopenCheck::registerMatchers`
- `CloexecFopenCheck::check`

Matched names and API spellings:
- `fopen`

## Control Flow
The check registers AST matchers for the target pattern, binds key AST nodes by name, and receives each match in `check()`. The callback verifies semantic and source-location guards, constructs diagnostics, and attaches fix-it edits where the source range is safe.

## Dependencies
Direct includes: `"CloexecFopenCheck.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`. Matched API spellings include `fopen`.

## Integration Points
Compiled into the `android` clang-tidy module, registered by that module, and exercised by clang-tidy through the standard check lifecycle.

## Risks
matcher precision is the main risk: broad patterns cause noise and narrow patterns miss real cases.

## Test/Build Signals
Build signal: the owning module compiles and the check class links through its factory registration. Test signal: a lit test invoking `android-cloexec-fopen` should cover positive matches, negative matches, and diagnostic wording.
