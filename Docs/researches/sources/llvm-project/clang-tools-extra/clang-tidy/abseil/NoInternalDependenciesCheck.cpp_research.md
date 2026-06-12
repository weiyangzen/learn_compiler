# Research: sources/llvm-project/clang-tools-extra/clang-tidy/abseil/NoInternalDependenciesCheck.cpp

## Purpose
warns when non-Abseil code references `absl::internal` implementation namespaces.

## Important APIs/Data Structures
- `NoInternalDependenciesCheck::registerMatchers`
- `NoInternalDependenciesCheck::check`

Diagnostics and rewrite messages:
- `do not reference any 'internal' namespaces; those implementation`

Matched names and API spellings:
- `absl`

## Control Flow
The check registers AST matchers for the target pattern, binds key AST nodes by name, and receives each match in `check()`. The callback verifies semantic and source-location guards, constructs diagnostics, and attaches fix-it edits where the source range is safe.

## Dependencies
Direct includes: `"NoInternalDependenciesCheck.h"`, `"AbseilMatcher.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`. Matched API spellings include `absl`.

## Integration Points
Compiled into the `abseil` clang-tidy module, registered by that module, and exercised by clang-tidy through the standard check lifecycle.

## Risks
matcher precision is the main risk: broad patterns cause noise and narrow patterns miss real cases.

## Test/Build Signals
Build signal: the owning module compiles and the check class links through its factory registration. Test signal: a lit test invoking `abseil-no-internal-dependencies` should cover positive matches, negative matches, and diagnostic wording.
