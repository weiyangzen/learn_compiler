# Research: sources/llvm-project/clang-tools-extra/clang-tidy/misc/UnusedParametersCheck.cpp

## Purpose
Implements a check for unused function parameters, with fix-its that either comment out parameter names or remove parameters and corresponding call arguments when safe.

## Important APIs/Data Structures
Options are `StrictMode`, `IgnoreVirtual`, and `IgnoreMacroParameters`. `IndexerVisitor` is a `RecursiveASTVisitor` that indexes direct call sites and non-call references to functions. Helper functions compute source ranges for removing parameters and arguments.

## Control Flow
`registerMatchers` binds function definitions with bodies and parameters, excluding naked functions. `check` skips functions without written prototypes, template instantiations, ignored virtuals, lambda static invokers, used/referenced/unnamed/unused-attributed parameters, parameters followed by attributes, macro parameters when configured, and empty bodies in non-strict mode. `warnOnUnusedParameter` lazily builds the call/reference index, then either comments out the parameter name for externally visible, non-main-file, referenced, override, or lambda functions, or removes the parameter from redeclarations and all indexed call arguments.

## Dependencies
Uses clang AST matchers, recursive AST visitor, lambda helpers, attributes, source manager, lexer, and clang-tidy diagnostics.

## Integration Points
Registered as `misc-unused-parameters`; fix-its coordinate declarations and call sites across the TU.

## Risks
Removing parameters is only safe for local unreferenced functions. The index is direct-call oriented and intentionally falls back to commenting names for externally visible or indirectly referenced functions. Attribute placement and C language rules constrain fix-its.

## Test/Build Signals
Tests should cover strict/non-strict mode, virtual ignores, macro parameters, attributes after parameters, external visibility, redeclarations, call-site removal, lambdas, overrides, C versus C++ behavior, and empty bodies.
