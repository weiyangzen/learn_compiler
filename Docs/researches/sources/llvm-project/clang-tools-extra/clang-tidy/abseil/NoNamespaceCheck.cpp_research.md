# Research: sources/llvm-project/clang-tools-extra/clang-tidy/abseil/NoNamespaceCheck.cpp

## Purpose
warns when user code opens the reserved `absl` namespace.

## Important APIs/Data Structures
- `NoNamespaceCheck::registerMatchers`
- `NoNamespaceCheck::check`

Diagnostics and rewrite messages:
- `namespace 'absl' is reserved for implementation of the Abseil library`

Matched names and API spellings:
- `::absl`

## Control Flow
The check registers AST matchers for the target pattern, binds key AST nodes by name, and receives each match in `check()`. The callback verifies semantic and source-location guards, constructs diagnostics, and attaches fix-it edits where the source range is safe.

## Dependencies
Direct includes: `"NoNamespaceCheck.h"`, `"AbseilMatcher.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`. Matched API spellings include `::absl`.

## Integration Points
Compiled into the `abseil` clang-tidy module, registered by that module, and exercised by clang-tidy through the standard check lifecycle.

## Risks
matcher precision is the main risk: broad patterns cause noise and narrow patterns miss real cases.

## Test/Build Signals
Build signal: the owning module compiles and the check class links through its factory registration. Test signal: a lit test invoking `abseil-no-namespace` should cover positive matches, negative matches, and diagnostic wording.
