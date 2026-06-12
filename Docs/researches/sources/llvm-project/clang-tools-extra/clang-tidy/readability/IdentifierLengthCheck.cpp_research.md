# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/IdentifierLengthCheck.cpp

## Purpose
Implements a readability check that warns when variable, binding, loop counter, exception variable, or parameter names are shorter than configured minimum lengths.

## Important APIs/Data Structures
The file defines default minimum lengths, ignored-name regular expressions, and a shared diagnostic string. The helper `countLinesToLastUse` uses `utils::decl_ref_expr::allDeclRefExprs` to compute a name’s live line span inside its function. `WarnIfTooShort` centralizes identifier, regex, and short-lived checks.

## Control Flow
The constructor loads length, regex, and `LineCountThreshold` options. `registerMatchers` only registers each matcher when the relevant minimum length is greater than one. `check` identifies which binding fired, then validates name length, ignored regex, and short-lived exemption before emitting a diagnostic.

## Dependencies
Depends on clang AST matchers, `DeclRefExprUtils`, LLVM regex, and source-manager line numbers.

## Integration Points
The check integrates with clang-tidy option storage and standard diagnostics. It has no fix-it path; it only reports naming issues.

## Risks
Short-lived detection only works for declarations whose context is a `FunctionDecl`; declarations outside functions do not get that exemption. Regex configuration is powerful but can suppress broad classes of names.

## Test/Build Signals
Tests should cover each identifier category, regex exemptions, line-count exemptions, structured bindings, loop counters, catch variables, parameters, and defaults.
