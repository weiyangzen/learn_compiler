# Research: sources/llvm-project/lldb/source/Plugins/ExpressionParser/Clang/ClangModulesDeclVendor.h

## Purpose

`ClangModulesDeclVendor.h` declares LLDB's Clang-module-backed `DeclVendor`. It provides a target-scoped interface for loading modules, finding declarations, and enumerating macros from imported modules.

## Important APIs and Data Structures

- `ClangModulesDeclVendor` derives from `DeclVendor` with kind `eClangModuleDeclVendor`.
- `ModulePath`, `ModuleID`, and `ModuleVector` describe module identity and priority.
- `Create(Target &target)` constructs a vendor for targets/platforms that support modules.
- `AddModule(...)` loads an exact `SourceModule` path and optionally reports re-exports.
- `AddModulesForCompileUnit(...)` imports all modules referenced by a compile unit.
- `ForEachMacro(...)` enumerates effective macro definitions.
- `LanguageSupportsClangModules(...)` filters languages.

## Control flow

Clients create the vendor through the factory, add target/debug-info modules, then issue decl or macro queries. Module IDs from `AddModule` and hand-loaded state are passed back to `ForEachMacro` in priority order.

## Dependencies

The header depends on LLDB `DeclVendor`, `SourceModule`, platform/target-facing types, LLVM error/string refs through method signatures, and standard vectors/sets.

## Integration points

This is the module import service used by `ClangPersistentVariables`, `ClangUserExpression`, and expression declaration lookup. It connects LLDB compile-unit module metadata to Clang's module loader.

## Risks

`ModuleID` is an opaque pointer-sized integer, so clients must not interpret it beyond identity. Module support is language and platform dependent, and load failures are non-fatal to expressions but can change lookup/macros.

## Test/Build Signals

Signals include successful factory creation only on module-capable platforms, correct language gating, module imports from compile units, declaration lookup from imported modules, and macro enumeration respecting module priority.
