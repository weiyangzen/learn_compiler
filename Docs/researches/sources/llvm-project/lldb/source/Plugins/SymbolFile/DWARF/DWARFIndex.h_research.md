# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/DWARF/DWARFIndex.h

## Purpose
`DWARFIndex.h` declares the abstract interface for DWARF symbol indexes in LLDB. It defines the lookup contract that manual indexes and accelerator-table-backed indexes must satisfy.

## Important APIs/data structures
`DWARFIndex` owns a `Module &m_module` and `StatsDuration m_index_time`. Its virtual API includes `Preload`, global-variable lookups by name/regex/unit, Objective-C lookups, type lookups by name/context/query, namespace lookups, function lookups by lookup info or regex, `Dump`, and statistics access. Protected helpers include `ProcessFunctionDIE`, `DIERefCallbackImpl`, `GetFullyQualifiedTypeImpl`, `ProcessTypeDIEMatchQuery`, and `ProcessNamespaceDieMatchParents`.

## Control flow
Concrete implementations enumerate candidate DIEs from their storage and pass them through callbacks. The base class supplies slower generic implementations for some higher-level queries by calling simpler virtual methods and filtering each candidate.

## Dependencies
The header depends on local `DIERef`, `DWARFDIE`, and `DWARFFormValue`, LLVM accelerator-table support, LLDB `Module`, `Statistics`, enums, `RegularExpression`, `CompilerDeclContext`, and `TypeQuery`.

## Integration points
`ManualDWARFIndex` and `DebugNamesDWARFIndex` are direct subclasses. `SymbolFileDWARF` uses the interface to service debugger lookup requests without caring whether data came from `.debug_names`, Apple accelerator tables, or a manual scan.

## Risks
The callback-based API depends on implementers honoring `IterationAction::Stop`. Several methods document that the incoming `DWARFUnit` should be the skeleton unit when possible, which matters for split DWARF. Base implementations can be slower because they may inspect full DIE parent chains.

## Test/build signals
Build coverage should include all derived classes. Runtime tests should verify consistent results between manual and accelerator-backed indexes, stop-callback behavior, index timing reset, and partial fallback behavior.
