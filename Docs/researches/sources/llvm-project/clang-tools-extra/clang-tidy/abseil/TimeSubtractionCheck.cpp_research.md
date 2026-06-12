# Research: sources/llvm-project/clang-tools-extra/clang-tidy/abseil/TimeSubtractionCheck.cpp

## Purpose
rewrites subtraction involving `absl::ToUnix*` conversions into the time domain.

## Important APIs/Data Structures
- `insideMacroDefinition`
- `isConstructorAssignment`
- `isArgument`
- `isReturn`
- `parensRequired`
- `TimeSubtractionCheck::emitDiagnostic`
- `TimeSubtractionCheck::registerMatchers`
- `TimeSubtractionCheck::check`

Diagnostics and rewrite messages:
- `perform subtraction in the time domain`

Matched names and API spellings:
- `::absl::`

## Control Flow
The check registers AST matchers for the target pattern, binds key AST nodes by name, and receives each match in `check()`. The callback verifies semantic and source-location guards, constructs diagnostics, and attaches fix-it edits where the source range is safe.

## Dependencies
Direct includes: `"TimeSubtractionCheck.h"`, `"DurationRewriter.h"`, `"clang/AST/ASTContext.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`, `"clang/Lex/Lexer.h"`, `<optional>`. Matched API spellings include `::absl::`. Uses shared Abseil duration/time rewrite helpers.

## Integration Points
Compiled into the `abseil` clang-tidy module, registered by that module, and exercised by clang-tidy through the standard check lifecycle.

## Risks
macro expansions can make source ranges invalid or unsafe for automatic fixes; fix-its must preserve precedence, overload resolution, include style, and formatting.

## Test/Build Signals
Build signal: the owning module compiles and the check class links through its factory registration. Test signal: a lit test invoking `abseil-time-subtraction` should cover positive matches, negative matches, and diagnostic wording. Fix-it tests should verify rewritten source with `CHECK-FIXES`.
