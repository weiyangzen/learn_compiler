# Research: sources/llvm-project/flang/lib/Optimizer/Support/InternalNames.cpp

## Purpose

`InternalNames.cpp` implements Flang's FIR name uniquing and deconstruction rules. It creates stable internal names for modules, procedures, variables, common blocks, type descriptors, dispatch tables, generated symbols, and related runtime metadata.

## Important APIs and Data Structures

- `fir::NameUniquer` methods generate names such as `doCommonBlock()`, `doConstant()`, `doDispatchTable()`, `doGenerated()`, `doIntrinsicTypeDescriptor()`, `doProcedure()`, `doType()`, `doTypeDescriptor()`, `doVariable()`, and `doNamelistGroup()`.
- `doProgramEntry()` returns `main-entry-name` override or `_QQmain`.
- `deconstruct()` parses uniqued names into `NameKind` and `DeconstructedName`.
- Query helpers include `isExternalFacingUniquedName()`, `needExternalNameMangling()`, `belongsToModule()`, and `isModuleScopeDataUniquedName()`.
- Type metadata helpers include `getTypeDescriptorName()`, `getTypeDescriptorAssemblyName()`, `getTypeDescriptorBindingTableName()`, and `getComponentInitName()`.
- Utility helpers include `dropTypeConversionMarkers()`, `replaceSpecialSymbols()`, and `isSpecialSymbol()`.

## Control Flow

Name generation builds strings with the `_Q` prefix, ancestor tags for modules/submodules/procedures/block IDs, kind tags, and final entity tags. Deconstruction reverses this by scanning tag characters and collecting modules, procs, block IDs, kinds, and entity names. Special-symbol replacement maps dots to `X` for assembly-facing names.

## Dependencies

The file depends on FIR internal-name declarations, FIR type constants, MLIR diagnostics/types, LLVM command-line support, and C++ regex. The `main-entry-name` command-line option is registered globally.

## Integration Points

Generated names are consumed by lowering, symbol tables, type descriptor generation, external name conversion, compiler-generated-name conversion, debug reporting, alias analysis classification, and runtime metadata lookup. `Utils.cpp` uses these routines for type descriptor and presentable function names.

## Risks

The mangling grammar is ABI- and tooling-sensitive. Changing tags, casing, or separators can break symbol lookup, external-name conversion, assembly names, runtime metadata, and deconstruction logic. `readName()` permits `X` after special-symbol replacement, so changes to replacement rules must remain compatible with parsing.

## Test and Build Signals

Build signals include successful linkage of all `NameUniquer` methods. Tests should round-trip generated names through `deconstruct()`, cover modules/submodules/procedure ancestors, block IDs, positive and negative kinds, main-entry override, external-facing detection, module-scope data detection, type descriptor names, special-symbol replacement, and boxproc suffix stripping.
