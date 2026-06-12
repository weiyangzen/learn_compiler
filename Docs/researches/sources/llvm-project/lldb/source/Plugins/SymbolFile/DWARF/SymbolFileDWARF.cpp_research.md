# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/DWARF/SymbolFileDWARF.cpp

## Purpose

`SymbolFileDWARF.cpp` implements LLDB's primary `SymbolFileDWARF` plugin. It turns DWARF sections from an object file, dSYM, split-DWARF skeleton, `.dwo`, `.dwp`, or Darwin debug-map object into LLDB compile units, functions, blocks, line tables, types, variables, namespaces, imported modules, call edges, and diagnostics. The file is the high-level coordinator between raw DWARF data (`DWARFContext`, `DWARFDebugInfo`, `DWARFUnit`, DIE wrappers), LLDB's `SymbolFile` API, the language type systems, accelerator indexes, and special relocation paths for debug maps and split DWARF.

## Important APIs and Data Structures

The main API surface is the `SymbolFileDWARF` method set declared in the header and implemented here: plugin lifecycle (`Initialize`, `Terminate`, `CreateInstance`), ability detection (`CalculateAbilities`), compile-unit parsing (`CalculateNumCompileUnits`, `ParseCompileUnitAtIndex`, `ParseCompileUnit`), symbol-context resolution, lookup APIs, type completion, variable parsing, and separate-debug-info reporting.

Important owned state used in this implementation includes `m_context` for section-backed DWARF access, lazily-created `m_info` for `DWARFDebugInfo`, `m_abbr` for `.debug_abbrev`, `m_index` for one of `AppleDWARFIndex`, `DebugNamesDWARFIndex`, or `ManualDWARFIndex`, DIE/type and DIE/variable caches, `m_external_type_modules`, `m_type_unit_support_files`, the CU translation table for type units, and split-DWARF state for `.dwo` and `.dwp`.

`DIERef` is central to identity. Public LLDB user ids are converted back to `DIERef`, and `GetDIERefSymbolFile` may redirect resolution to another `SymbolFileDWARF` when the id points into a debug-map OSO file, `.dwo`, or `.dwp`.

The type path is mediated by `DWARFASTParser` and language `TypeSystem` instances. `GetTypeSystemForLanguage`, `GetDWARFParser`, `ParseType`, `ResolveType`, `CompleteType`, and `FindDefinitionDIE` bridge DWARF DIEs into LLDB `Type`, `CompilerType`, `CompilerDecl`, and `CompilerDeclContext` objects.

## Control flow

Initialization first computes the lowest code address, then chooses an index. It prefers Apple accelerator tables, then DWARF v5 `.debug_names`, and falls back to `ManualDWARFIndex`. Ability calculation validates DWARF sections, rejects unsupported forms, enforces the DIE offset size limit, and advertises compile-unit/function/block/type/variable/line-table capabilities based on available sections.

Compile-unit parsing maps LLDB compile-unit indexes to DWARF units, skipping type units through `BuildCuTranslationTable` when necessary. `ParseCompileUnit` either asks a debug map to manufacture the outer compile unit, lazily initializes DWARF v5 split-DWARF skeleton units from support-file data, or eagerly reads the unit DIE name, language, compilation directory, and source remapping.

Function and block parsing starts from `DW_TAG_subprogram` DIEs. `ParseFunction` reads address ranges, filters ranges below `m_first_code_address`, applies debug-map address fixups, and delegates AST-level function construction to the parser. `ParseBlocksRecursive` walks lexical blocks and inlined subroutines, records ranges relative to the function low PC, and attaches inline declaration/call-site metadata.

Line and support-file parsing use LLVM's DWARF line parser. `ParseSupportFiles` reads the line table prologue and populates `SupportFileList`, including embedded source via a lazy materializing support-file wrapper. `ParseLineTable` converts LLVM line-table sequences to LLDB sequences, filters dead-stripped low addresses, and relinks object-file line addresses through `SymbolFileDWARFDebugMap` when needed.

Lookup APIs are index-driven. Global-variable, function, namespace, Objective-C method, Objective-C class, and type queries go through `m_index`, then resolve candidate DIEs lazily into LLDB objects. Type lookup handles mangled searches, simple template names from `-gsimple-template-names`, declaration-context checks, and fallback into external Clang modules discovered from DWO breadcrumbs.

Variable parsing is split between global and function contexts. `ParseVariableDIE` extracts name, linkage name, declaration, type reference, constant/location forms, artificial/external flags, and storage scope. It classifies arguments, globals, statics, locals, thread locals, and constant values; fixes object-file addresses through debug maps; and builds `Variable` objects with `DWARFExpressionList` locations.

Split-DWARF control flow resolves `.dwp` once, then per-CU `.dwo` files by checking direct paths, `DW_AT_comp_dir`, executable directory, debug-file search paths, and plugin symbol-file locators. Separate-debug-info reporting and frame-variable diagnostics expose DWO load failures.

## Dependencies

This file depends heavily on LLVM DWARF parsing APIs (`llvm::DWARFDebugLine`, `llvm::DWARFDebugAbbrev`, address ranges, data extractors, errors, and support utilities), LLDB core/symbol abstractions (`Module`, `ObjectFile`, `CompileUnit`, `Function`, `Block`, `LineTable`, `Variable`, `Type`, `TypeMap`, `SymbolContext`), LLDB target utilities (`Target`, `StackFrame`, statistics), Clang type support (`TypeSystemClang`, `DWARFASTParserClang`, `ClangModulesDeclVendor`, `ClangUtil`), and DWARF plugin components such as `DWARFUnit`, `DWARFCompileUnit`, `DWARFTypeUnit`, `DWARFDebugInfo`, `DWARFDebugAranges`, `DWARFFormValue`, `DWARFDebugMacro`, and the index implementations.

File-system and module lookup dependencies matter for split DWARF and external modules: `FileSystem`, `Host`, `ModuleList`, `ModuleSpec`, `PluginManager::LocateExecutableSymbolFile`, and target debug-file search paths all participate in resolving external debug info.

## Integration points

`SymbolFileDWARF` implements the `SymbolFileCommon`/`SymbolFile` contract consumed by LLDB's symbol vendor and module system. Its `GetModuleMutex` intentionally locks the debug-map owning module when this DWARF file is an OSO child, so operations across main executable and object-file DWARF share one synchronization domain.

`SymbolFileDWARFDebugMap` is integrated through `SetDebugMapModule`, `GetDebugMapSymfile`, `FixupAddress`, debug-map compile-unit creation, line-table relinking, OSO file-address translation, and fallback definition lookup across object files.

Split DWARF integration routes DIE references and debug-info-size/statistics reporting to `SymbolFileDWARFDwo` instances. DWP files use the sentinel `DIERef::k_file_index_mask`, while normal DWO files use the unit index stored in the `DIERef`.

Language integration is intentionally late-bound. DWARF language values map to LLDB `LanguageType`, which selects the type system and parser for declarations, types, functions, call edges, and source-level context.

## Risks

Address translation is a high-risk area. The same code must operate on linked executable addresses, object-file addresses, line-table rows, variable `DW_OP_addr` expressions, TLS locations, and call-site PCs. Incorrect use of `FixupAddress` or OSO range maps can produce wrong breakpoints, variables, or line entries.

DIE identity is subtle because user ids may point into another symbol file. Any path that bypasses `GetDIE` or `GetDIERefSymbolFile` risks resolving a DIE offset in the wrong file, especially with debug maps, DWO, and DWP.

Lazy parsing and caches create reentrancy concerns. `DIE_IS_BEING_PARSED`, forward-declaration maps, DIE-to-type maps, and module locks are used to avoid recursive type construction and races. Type completion can cross symbol files and import Clang ASTs, so stale mappings or incorrect declaration/definition matching can corrupt type identity.

Malformed or partial DWARF is expected in practice. This file has many guards for unsupported forms, bad line tables, missing DWO names, missing `.dwo` files, invalid location expressions, missing compile directories, and absent variable DIEs. Error handling must preserve degraded debugging rather than crashing.

Performance risk comes from eager DIE walks, fallback manual indexes, scanning compile units for source locations, and loading external modules or DWO files. Progress reporting and lazy parsing reduce but do not remove the cost.

## Test/Build Signals

Build signals include successful compilation of the DWARF plugin against LLVM DWARF APIs, generated `SymbolFileDWARFProperties.inc` includes, Clang type-system headers, and all LLDB symbol interfaces overridden here. Unsupported form detection in `CalculateAbilities` is an early runtime signal that a file cannot be loaded by this plugin.

Useful runtime/test signals are: loading a DWARF object creates compile units; function lookup resolves subprogram DIEs; line-table lookup returns remapped source locations; global/local variables parse with correct scopes and locations; forward declarations complete from definitions; split-DWARF reports loaded and failed DWO/DWP files; debug-map OSO files relink addresses; and `CalculateFrameVariableError` reports missing DWO or no variable information instead of generic failure.

