# Research: sources/llvm-project/lld/include/lld/Common/DWARF.h

## Purpose
Declares a cache wrapper for querying DWARF line and variable location information used in diagnostics and symbol reporting.

## Important APIs/Data Structures
`DWARFCache` owns a `DWARFContext`, cached line tables, and a `DenseMap<StringRef, VarLoc>`. It exposes `getDILineInfo`, `getVariableLoc`, and `getContext`.

## Control Flow
The implementation lazily or eagerly derives line-table and variable mappings from DWARF, then services offset/section and variable-name lookups without re-parsing the whole context.

## Dependencies
Depends on LLVM DWARF context and line-table APIs plus common LLVM type imports.

## Integration Points
Integrated by backends that improve diagnostics for relocations, undefined symbols, or duplicate definitions using debug info.

## Risks
DWARF ownership and cached `StringRef` lifetimes must remain tied to the underlying context. Invalid or stripped debug info must produce empty optionals rather than hard failures.

## Test/Build Signals
Debug-info diagnostic tests and builds with DWARF-enabled object handling provide coverage.
