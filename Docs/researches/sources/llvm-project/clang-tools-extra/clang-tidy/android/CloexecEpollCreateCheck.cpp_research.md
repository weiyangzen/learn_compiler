# Research: sources/llvm-project/clang-tools-extra/clang-tidy/android/CloexecEpollCreateCheck.cpp

## Purpose
replaces `epoll_create` with `epoll_create1(EPOLL_CLOEXEC)`.

## Important APIs/Data Structures
- `CloexecEpollCreateCheck::registerMatchers`
- `CloexecEpollCreateCheck::check`

Matched names and API spellings:
- `epoll_create`

## Control Flow
The check registers AST matchers for the target pattern, binds key AST nodes by name, and receives each match in `check()`. The callback verifies semantic and source-location guards, constructs diagnostics, and attaches fix-it edits where the source range is safe.

## Dependencies
Direct includes: `"CloexecEpollCreateCheck.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`. Matched API spellings include `epoll_create`.

## Integration Points
Compiled into the `android` clang-tidy module, registered by that module, and exercised by clang-tidy through the standard check lifecycle.

## Risks
matcher precision is the main risk: broad patterns cause noise and narrow patterns miss real cases.

## Test/Build Signals
Build signal: the owning module compiles and the check class links through its factory registration. Test signal: a lit test invoking `android-cloexec-epoll-create` should cover positive matches, negative matches, and diagnostic wording.
