# Research: sources/llvm-project/clang-tools-extra/clang-tidy/cppcoreguidelines/InterfacesGlobalInitCheck.cpp

## Purpose
Implements detection of non-local variable initialization depending on another non-local variable that may not have been initialized yet.

## Important APIs/data structures
Defines matcher fragments for global variable declarations and descendant references to undefined global variables.

## Control flow
`registerMatchers()` selects global/namespace/class-scope variable definitions with initializers that reference a matching non-definition global declaration. `check()` ignores macro locations, then suppresses if the referenced variable's definition appears earlier in the translation unit; otherwise it diagnoses initialization-order risk.

## Dependencies
Uses AST matchers, source-manager translation-unit ordering, global storage and definition APIs.

## Integration points
Registered as `cppcoreguidelines-interfaces-global-init` in the listed module.

## Risks
The check is translation-unit order based and cannot model cross-TU initialization order fully; macro-origin definitions are ignored.

## Test/build signals
Tests should cover forward declarations, earlier/later definitions, namespace/class-scope variables, constexpr/constinit exclusions, macros, and initializer descendant references.
