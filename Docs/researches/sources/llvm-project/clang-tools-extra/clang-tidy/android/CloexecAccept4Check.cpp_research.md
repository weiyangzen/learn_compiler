# Research: sources/llvm-project/clang-tools-extra/clang-tidy/android/CloexecAccept4Check.cpp

## Purpose
adds `SOCK_CLOEXEC` to `accept4` flags.

## Important APIs/Data Structures
- `CloexecAccept4Check::registerMatchers`
- `CloexecAccept4Check::check`

Matched names and API spellings:
- `sockaddr`
- `socklen_t`
- `accept4`

## Control Flow
The check registers AST matchers for the target pattern, binds key AST nodes by name, and receives each match in `check()`. The callback verifies semantic and source-location guards, constructs diagnostics, and attaches fix-it edits where the source range is safe.

## Dependencies
Direct includes: `"CloexecAccept4Check.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`. Matched API spellings include `sockaddr`, `socklen_t`, `accept4`.

## Integration Points
Compiled into the `android` clang-tidy module, registered by that module, and exercised by clang-tidy through the standard check lifecycle.

## Risks
macro expansions can make source ranges invalid or unsafe for automatic fixes.

## Test/Build Signals
Build signal: the owning module compiles and the check class links through its factory registration. Test signal: a lit test invoking `android-cloexec-accept4` should cover positive matches, negative matches, and diagnostic wording.
