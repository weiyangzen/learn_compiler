# Research: sources/llvm-project/clang-tools-extra/clang-tidy/abseil/DurationAdditionCheck.cpp

## Purpose
`DurationAdditionCheck.cpp` detects arithmetic where an Abseil time conversion result is added to a numeric expression and rewrites the expression to add in the duration domain.

## Important APIs/Data Structures
Important APIs are `DurationAdditionCheck::registerMatchers()`, `check()`, `timeConversionFunction()`, `getScaleForTimeInverse()`, `getTimeInverseForScale()`, and `rewriteExprFromNumberToDuration()` from `DurationRewriter`.

## Control Flow
The matcher binds a `+` binary operator containing a call to an Abseil Unix-time conversion function. `check()` ignores invalid or macro expression locations, maps the conversion function to a `DurationScale`, chooses the inverse time factory, and replaces the whole binary expression with `FromUnix*(original_time_arg + converted_duration_side)` while preserving operand order.

## Dependencies
It depends on Clang AST matchers, AST context, tooling fix-it text extraction, optional scale lookup, and the shared Abseil duration rewriter helpers.

## Integration Points
The check is registered as `abseil-duration-addition` and shares conversion/factory knowledge with other duration checks through `DurationRewriter.cpp`.

## Risks
The fix uses source text for arguments and skips macro definitions. It assumes the matched conversion call is exactly one side after ignoring paren/implicit casts. Scale lookup can fail for unexpected function names, producing no diagnostic.

## Test/Build Signals
Test signals include diagnostics for `ToUnixSeconds(t) + n` and `n + ToUnixSeconds(t)`, fixes using `absl::FromUnixSeconds`, no diagnostics in macros, and correct use of duration factory wrappers for numeric operands.

