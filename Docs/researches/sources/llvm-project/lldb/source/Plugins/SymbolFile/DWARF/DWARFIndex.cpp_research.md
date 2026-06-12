# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/DWARF/DWARFIndex.cpp

## Purpose
`DWARFIndex.cpp` implements shared behavior for DWARF name indexes. Concrete indexes provide storage and enumeration, while this file centralizes filtering for functions, fully qualified types, type queries, namespace-parent queries, DIERef conversion, and invalid-reference reporting.

## Important APIs/data structures
Implemented methods include the virtual destructor, `ProcessFunctionDIE`, `DIERefCallbackImpl`, `ReportInvalidDIERef`, base `GetFullyQualifiedType`, `GetFullyQualifiedTypeImpl`, `GetTypesWithQuery`, `ProcessTypeDIEMatchQuery`, `GetNamespacesWithParents`, vector overload of `GetFunctions`, and `ProcessNamespaceDieMatchParents`.

## Control flow
Function lookup first filters by requested name type. For non-full lookups it compares mangled names or constructed demangled names with `Module::LookupInfo`. It rejects method/selector-only searches with a namespace context, verifies declaration context through `SymbolFileDWARF::DIEInDeclContext`, then handles full-name, selector, method, and base-function callbacks.

`DIERefCallbackImpl` turns `DIERef` or Apple accelerator entries into `DWARFDIE` and reports modified or invalid debug info if resolution fails. Type-query flow starts from basename lookup, then filters by language, mangled-name mode, module-search context, or type-lookup context. Namespace-parent flow wraps `GetNamespaces` with a declaration-context check.

## Dependencies
The file depends on `DWARFIndex.h`, `DWARFDebugInfoEntry.h`, `DWARFDeclContext.h`, ObjC language utilities, `DWARFDIE`, `SymbolFileDWARF`, LLDB `Mangled`, `Module`, and language/name-type enums.

## Integration points
`ManualDWARFIndex` and `DebugNamesDWARFIndex` both inherit these helpers. Symbol lookup, type lookup, namespace lookup, and Objective-C method lookup all flow through this common filtering layer.

## Risks
The filtering logic mixes name-type masks, language rules, and declaration contexts; subtle changes can broaden or narrow user-visible lookup results. `DIERefCallbackImpl` assumes the module's symbol file backing symbol file is a `SymbolFileDWARF`.

## Test/build signals
Useful tests include function lookup by basename/fullname/method/selector, parent-context filtering, ObjC selector handling, type queries by language and mangled name, and invalid accelerator DIE references.
