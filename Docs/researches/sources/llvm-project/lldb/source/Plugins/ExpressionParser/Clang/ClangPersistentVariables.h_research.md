# Research: sources/llvm-project/lldb/source/Plugins/ExpressionParser/Clang/ClangPersistentVariables.h

## Purpose

`ClangPersistentVariables.h` declares the Clang implementation of `PersistentExpressionState`. It stores variables and declarations that survive across expression invocations for a target.

## Important APIs and Data Structures

- `ClangPersistentVariables` extends `PersistentExpressionState` with LLVM RTTI.
- Factory methods create persistent `ExpressionVariableSP`s.
- `GetNextPersistentVariableName()` and `GetNextExprFileName()` allocate `$N` variables and `<user expression N>` filenames.
- `PersistentDecl` stores a `clang::NamedDecl *` plus weak `TypeSystemClang`.
- `m_hand_loaded_clang_modules` stores module IDs used as high-priority macro sources.
- Lazy `m_ast_importer_sp` and `m_modules_decl_vendor_sp` provide AST/module services.

## Control flow

Expression parsing fetches this state from the target, creates/imports variables through it, registers persistent declarations from top-level expressions, and later resolves types/declarations by name in future parses.

## Dependencies

The header depends on `ClangExpressionVariable`, `ClangModulesDeclVendor`, `ExpressionVariable`, LLVM `DenseMap`, Clang named declarations, target/type-system forward declarations, and `std::optional`.

## Integration points

It is the central persistence point for `ClangUserExpression`, `IRForTarget`, AST importing, module auto-import, and materializer result delegates.

## Risks

Stored declarations are raw Clang pointers tied to their AST context; the weak context must still lock for type lookup. Hand-loaded module priority affects macro behavior, so ordering is semantically meaningful.

## Test/Build Signals

Signals include persistent result variables visible in later expressions, top-level type declarations resolvable after definition, enum constants persisting, imported module macros available in later parses, and no crashes when target persistent state is absent.
