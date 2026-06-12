# Research: sources/llvm-project/lld/Common/DWARF.cpp

## Purpose
This file implements `DWARFCache`, a lightweight cache over LLVM DWARF debug data used by lld diagnostics. It gathers line tables and external variable declaration locations so link errors can report source file and line information for references and definitions.

## Important APIs/Data Structures
`DWARFCache` owns a `std::unique_ptr<DWARFContext> dwarf`, a list of line tables, and a `variableLoc` map from variable names to line-table/file/line metadata. The constructor scans compile units, records usable line tables, and indexes external `DW_TAG_variable` DIEs by linkage name or normal name. `getVariableLoc` returns an absolute file path and line for a named data object. `getDILineInfo` searches cached line tables for a section-relative address.

## Control Flow
Construction walks all compile units and handles line-table errors by warning rather than failing the link. For each variable DIE, it filters to external variables with valid declaration file indexes, then stores declaration line metadata. Later, COFF or ELF diagnostic code queries variables by symbol name or addresses by section offset to enrich unresolved and duplicate symbol messages.

## Dependencies
The file depends on `lld/Common/DWARF.h`, lld warning diagnostics, and LLVM DWARF context, compile unit, DIE, line table, and `DILineInfo` APIs.

## Integration Points
COFF symbol diagnostics call into object-file debug caches for source locations. Other lld ports can use the common cache for similar diagnostics. Warnings are emitted through the common error handler.

## Risks
Malformed DWARF is tolerated with warnings, so diagnostics may degrade silently to object-file names. Name lookup is exact and may miss variables without linkage/name attributes. The address lookup linearly scans line tables, so very large debug inputs can affect diagnostic cost.

## Test/Build Signals
Tests should cover undefined/duplicate diagnostics with DWARF line information, external variable definition locations, missing or malformed line tables, absent names, and objects without debug info. Build signals include compatibility with LLVM DWARF API changes.
