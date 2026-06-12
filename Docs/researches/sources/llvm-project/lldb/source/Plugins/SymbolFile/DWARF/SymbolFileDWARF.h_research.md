# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/DWARF/SymbolFileDWARF.h

## Purpose

`SymbolFileDWARF.h` declares LLDB's main DWARF `SymbolFile` implementation. It defines the public and protected contract for parsing DWARF-backed debug information into LLDB symbols, exposes hooks used by debug maps and split DWARF, and records the caches and coordination state needed by the implementation.

## Important APIs and Data Structures

`SymbolFileDWARF` derives from `SymbolFileCommon` and implements the `SymbolFile` plugin interface. Public overrides cover compile-unit metadata, functions, line tables, macros, support files, optimization state, imports, blocks, variables, dynamic arrays, type completion, declaration contexts, symbol-context resolution, global/function/type/namespace lookup, type-system access, preloading, statistics, separate-debug-info reporting, call-edge parsing, and frame-variable diagnostics.

The class exposes DWARF-specific APIs such as `DebugAbbrev`, `DebugInfo`, `SupportedVersion`, `GetDIE`, `GetDIERefSymbolFile`, `GetDwoSymbolFileForCompileUnit`, `GetDWOId`, `GetSkeletonUnit`, `GetDWARFContext`, `GetDWARFParser`, and language conversion helpers. These APIs let other DWARF plugin components work with the same DIE identity and parser model.

Key aliases and caches include `ExternalTypeModuleMap`, `DIEToVariableSP`, `TypeSet`, `GlobalVariableMap`, `DebugMacrosMap`, `DIERefSet`, and `NameToOffsetMap`. Important member fields include `m_context`, `m_info`, `m_abbr`, `m_index`, `m_external_type_modules`, `m_unique_ast_type_map`, `m_die_to_type`, `m_die_to_variable_sp`, `m_forward_decl_compiler_type_to_die`, `m_type_unit_support_files`, `m_lldb_cu_to_dwarf_unit`, `m_first_code_address`, parse/index statistics, DWO/DWP state, and optional file index.

Friend declarations are significant. `SymbolFileDWARFDebugMap`, `SymbolFileDWARFDwo`, `DebugMapModule`, `DWARFCompileUnit`, `DWARFDIE`, and `DWARFASTParser` are allowed to coordinate with private state because DWARF parsing crosses object-file, unit, DIE, and AST-parser boundaries.

## Control flow

The header organizes the control flow into layers. Public `SymbolFile` entry points are the methods LLDB calls. Protected methods implement the internal parse steps: section loading, compile-unit conversion, DWARF compile-unit lookup, function parsing, block parsing, type parsing, support-file parsing, variable parsing, lookup helpers, address fixups, global address-map construction, external module discovery, CU translation, DWP discovery, and first-code-address initialization.

Type resolution flows through `ResolveTypeUID`, `GetTypeForDIE`, `ParseType`, `CompleteType`, and `FindDefinitionDIE`. Forward declarations are tracked by compiler type, and the complete definition can be found in the same file or via a debug map.

Variable parsing flows through `ParseVariablesForContext`, `ParseVariableDIECached`, `ParseVariableDIE`, `ParseAndAppendGlobalVariable`, `ParseVariablesInFunctionContext`, recursive block scanning, and block variable-list population.

DIE routing is explicit: `GetDIE(lldb::user_id_t)` converts to `DIERef`; `GetDIE(const DIERef&)` picks the correct `SymbolFileDWARF`; and the optional file index identifies OSO, DWO, and DWP-backed symbol files.

## Dependencies

The declaration depends on LLDB core, expression, symbol, target, utility, and private headers for `SymbolFile`, `CompileUnit`, `SymbolContext`, `Type`, `Variable`, `DWARFExpressionList`, `DebugMacros`, `Statistics`, `StructuredData`, `RangeMap`, mutexes, and LLDB pointer aliases. It also depends on LLVM ADTs and threading utilities for dense maps, set vectors, once flags, and expected values.

DWARF-plugin dependencies in the header include `DWARFContext`, `DWARFDataExtractor`, `DWARFDefines`, `DWARFIndex`, `UniqueDWARFASTType`, and forward declarations for compile units, type units, DIEs, debug info, form values, debug maps, and DWO/DWP symbol files.

## Integration points

The plugin manager integrates through static `Initialize`, `Terminate`, `DebuggerInitialize`, `GetPluginNameStatic`, `GetPluginDescriptionStatic`, and `CreateInstance`.

LLDB's module and symbol-vendor layers integrate through the inherited `SymbolFile` overrides and `GetModuleMutex`. Debug-map integration uses `SetDebugMapModule`, `GetDebugMapSymfile`, `FixupAddress`, the optional file index, and friend access. Split-DWARF integration uses `GetDwoSymbolFileForCompileUnit`, `GetDwpSymbolFile`, `FindDwpSymbolFile`, `GetDWOId`, and `GetSkeletonUnit`.

Language/type-system integration is represented by `GetTypeSystemForLanguage`, static `GetTypeSystem`, static `GetDWARFParser`, and declaration helper methods. These make this class a coordinator rather than a language-specific parser.

## Risks

The header exposes a broad and stateful surface. Many methods depend on module locking, lazy initialization, and consistent ownership across `shared_ptr`, raw pointers, and caches. Callers that use protected/internal helpers without the expected lock or symbol-file routing can introduce races or wrong-file DIE lookups.

The optional file index is compact but subtle. It is overloaded for debug-map object files, `.dwo` files, and `.dwp`, so all DIE ids must preserve and interpret it consistently.

The DIE-to-type cache uses `DIE_IS_BEING_PARSED` as a sentinel raw pointer. This is efficient but fragile if code treats cached pointers uniformly without checking the sentinel.

Type units require an LLDB-to-DWARF CU translation table. Methods that assume compile-unit ids equal DWARF unit indexes can fail once type units are present.

## Test/Build Signals

Build signals include successful override matching against `SymbolFile` and `SymbolFileCommon`, availability of the generated property include files used by the implementation, and consistency with debug-map and DWO classes declared as friends.

Behavioral tests should exercise plugin creation, ability reporting, compile-unit indexing with and without type units, DIERef routing across main DWARF/debug-map/DWO/DWP files, lazy debug-info creation, type completion, variable caching, address fixup hooks, external module enumeration, separate-debug-info reporting, and statistics reset/reporting.

