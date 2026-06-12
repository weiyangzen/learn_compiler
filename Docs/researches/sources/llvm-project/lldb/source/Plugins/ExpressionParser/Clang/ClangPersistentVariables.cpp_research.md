# Research: sources/llvm-project/lldb/source/Plugins/ExpressionParser/Clang/ClangPersistentVariables.cpp

## Purpose

`ClangPersistentVariables.cpp` implements target-scoped persistent expression state for Clang languages. It creates persistent variables, tracks persistent declarations and result names, and lazily owns Clang AST/module import helpers.

## Important APIs and Data Structures

- `CreatePersistentVariable(...)` creates `ClangExpressionVariable` instances from value objects or explicit compiler types.
- `RemovePersistentVariable(...)` removes variables and may reuse the most recent result id.
- `RegisterPersistentDecl(...)`, `GetPersistentDecl(...)`, and `GetCompilerTypeFromPersistentDecl(...)` manage persistent Clang declarations.
- `GetClangASTImporter()` and `GetClangModulesDeclVendor()` lazily create helper services.
- `GetNextPersistentVariableName(...)` emits `$N` names.

## Control flow

Persistent variables are constructed and registered through inherited list management. Removal parses the variable name, and if it removed the latest numeric `$N`, decrements the counter. Persistent type lookup finds a stored `TypeDecl`, locks its `TypeSystemClang`, and returns a `CompilerType`. Enum registration also records each enumerator by name.

## Dependencies

The implementation depends on `ClangExpressionVariable`, `ClangASTImporter`, `ClangModulesDeclVendor`, `TypeSystemClang`, target state, Clang declarations, LLVM dense maps/string streams, and LLDB value/log utilities.

## Integration points

`ClangUserExpression` retrieves this state before parsing, result delegates ask it for names, `ClangExpressionDeclMap` uses its AST importer, and module auto-import uses its module vendor plus hand-loaded module list.

## Risks

The persistent declaration map keys by `const char *` from `ConstString`, so it assumes interned string lifetime. Reusing only the last removed id avoids gaps in a narrow case but does not compact arbitrary removals. `GetClangModulesDeclVendor()` may return null if the target/platform cannot create one.

## Test/Build Signals

Signals include `$0`, `$1`, etc. result naming, correct name reuse after deleting the latest result, persistent typedef/enum lookup across expressions, lazy AST importer reuse, and module vendor creation gated by target support.
