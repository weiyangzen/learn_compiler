# Research: sources/llvm-project/clang-tools-extra/clang-tidy/cppcoreguidelines/AvoidNonConstGlobalVariablesCheck.cpp

## Purpose
Implements diagnostics for globally accessible non-const variables and global pointers/references to non-const data.

## Important APIs/data structures
Uses options `AllowInternalLinkage` and `AllowThreadLocal`, matchers for global contexts, direct non-const variables, references to non-const, and pointers to non-const.

## Control flow
`registerMatchers()` builds context and storage filters based on options, then registers separate matchers for direct globals and indirections. `check()` emits direct-variable and indirection diagnostics; a variable can trigger both.

## Dependencies
Uses AST matchers, global/thread storage properties, namespace/translation-unit contexts, and clang-tidy option storage.

## Integration points
Registered as `cppcoreguidelines-avoid-non-const-global-variables` in the listed module.

## Risks
`AllowThreadLocal` is read but not stored in `storeOptions()` in this source, which can affect option discoverability; diagnostics intentionally do not provide fix-its.

## Test/build signals
Tests should cover namespace/TU/class-scope globals, anonymous namespaces, static storage, thread-local storage, const/reference/pointer cases, and option serialization including the missing stored option risk.
