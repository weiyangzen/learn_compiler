# Research: sources/llvm-project/lldb/source/Plugins/ExpressionParser/Clang/ClangModulesDeclVendor.cpp

## Purpose

`ClangModulesDeclVendor.cpp` implements LLDB's declaration vendor backed by Clang modules. It creates a private Clang compiler instance, imports modules referenced by debug info or user requests, exposes declarations by name, and reconstructs module macros for expression parsing.

## Important APIs and Data Structures

- `StoringDiagnosticConsumer` records diagnostics and tracks module-build progress.
- `ClangModulesDeclVendorImpl` owns diagnostic options, diagnostics engine, compiler invocation, compiler instance, parser, imported-module maps, and a `TypeSystemClang` for the internal AST.
- `AddModule(...)`, `AddModulesForCompileUnit(...)`, `FindDecls(...)`, and `ForEachMacro(...)` implement the public vendor behavior.
- `ReportModuleExports(...)` returns module IDs for re-exported modules.
- `Create(Target &)` builds the Clang invocation and parser.

## Control flow

Creation verifies platform module support, builds a Clang command line with module flags, target triple, cache path, search paths, and resource directory, then starts a syntax-only action and parser over a memory buffer. Adding a module loads any extra module map, checks for module visibility, loads the top-level module and requested submodule, makes it visible, records it, and reports exports. Lookup runs Clang Sema lookup in the translation unit. Macro enumeration ranks requested modules by priority and emits active `#define` text for matching module macros.

## Dependencies

This implementation depends heavily on Clang diagnostics, driver invocation, frontend, parser, preprocessor, Sema lookup, ASTReader, module APIs, LLVM error/path/thread utilities, `TypeSystemClang`, target/platform/module-list settings, compile units, source modules, and LLDB logging/progress.

## Integration points

`ClangPersistentVariables` lazily creates this vendor for a target. `ClangUserExpression` asks it to load modules from the current compile unit for automatic module import and macro visibility. `DeclVendor` clients use `FindDecls` to resolve names from imported Clang modules.

## Risks

The module importer can enter a fatal loader state that prevents further imports. Module search path and sysroot heuristics must be correct or module maps fail to load. Macro reconstruction is token-based and must preserve function-like/variadic spelling closely enough for expression parsing. Module visibility must be applied to the requested submodule or C++ name lookup can miss declarations from loaded modules.

## Test/Build Signals

Signals include successful LLDB builds, module auto-import tests, declarations from imported modules being found by expression lookup, macro definitions appearing with correct priority, useful diagnostics when module load fails, and progress/log messages for module builds/imports.
