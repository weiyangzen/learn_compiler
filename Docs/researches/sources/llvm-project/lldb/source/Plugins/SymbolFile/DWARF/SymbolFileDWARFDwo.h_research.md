# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/DWARF/SymbolFileDWARFDwo.h

## Purpose
`SymbolFileDWARFDwo.h` declares the split-DWARF DWO symbol-file adapter. The class represents debug information stored in a separate DWO object while intentionally reusing many semantic caches and services from the base `SymbolFileDWARF`.

## Important APIs/data structures
`SymbolFileDWARFDwo` derives from `SymbolFileDWARF` and participates in LLVM-style RTTI through its static `ID`, `isA`, and `classof`. Its public API exposes DWO compile-unit lookup by hash, DIE lookup, vendor opcode size/parsing, debug-info size, Objective-C method lookup, type-system lookup, global variable lookup, debug-index cache flags, frame-variable error flags, and `GetDIERefSymbolFile`.

Protected overrides expose shared base caches: DIE-to-type, DIE-to-variable, forward-declaration compiler-type-to-DIE, unique DWARF AST type map, definition DIE lookup, complete Objective-C definition lookup, and `FindSingleCompileUnit`.

## Control flow
Callers use the DWO object as a normal `SymbolFileDWARF`, but most cross-cutting state is redirected to the base symbol file. Local behavior is limited to section access, DWO compile-unit discovery, DWO debug-info sizing, and local DIE resolution when the `DIERef` file index matches this object.

## Dependencies
The header depends on `SymbolFileDWARF.h`, LLDB private enumerations, `DIERef`, `DWARFDIE`, `DWARFCompileUnit`, `UniqueDWARFASTTypeMap`, compiler types, variables, registers, and LLVM `Expected`/`DenseMap` through the inherited interfaces.

## Integration points
It integrates with split DWARF lookup in `SymbolFileDWARF`, the base symbol file's AST/type caches, LLDB's file-indexed DIE reference encoding, Objective-C type completion, and vendor DWARF opcode extension points.

## Risks
The class is intentionally asymmetric: DWO-local debug sections are used, but shared caches live in the base file. Future changes that store state in the DWO instead of forwarding could duplicate types or break cross-unit DIE identity. The single-CU helper documents a current support boundary for DWO files without usable unit indexes.

## Test/build signals
Tests should exercise DWO symbol loading, DWO ID/hash matching, DIE lookup that crosses back to the base symbol file, type uniquing across base and DWO units, and debug-info size reporting from the DWO object's own section list.
