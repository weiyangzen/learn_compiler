# Research: sources/llvm-project/bolt/lib/Passes/VeneerElimination.cpp

## Purpose
This file implements `VeneerElimination`, an AArch64 pass that removes linker-inserted veneer functions from the optimized code path. It identifies veneer functions, records their real destinations, marks veneers pseudo, and rewrites direct callers to target the ultimate destination.

## Important APIs and Data Structures
The main API is `VeneerElimination::runOnFunctions`. It uses an `unordered_map<const MCSymbol *, const MCSymbol *>` from veneer symbols to destination symbols, `BinaryFunction::isPossibleVeneer`, `setPseudo`, symbol iteration, and target-specific `MCPlusBuilder` helpers: `isTailCall`, `matchAbsLongVeneer`, `hasAnnotation("AArch64Veneer")`, `getTargetSymbol`, and `replaceBranchTarget`.

## Control Flow
The pass exits unless `-elim-link-veneers` is enabled and the binary target is AArch64. It first scans all binary functions for possible veneers that are not ignored. A veneer destination can come from a tail call's target symbol, from an absolute long veneer matched to a target address, or from an `AArch64Veneer` annotation. For each identified veneer, all of its symbols map to the destination and the function is marked pseudo.

After collecting mappings, the pass resolves veneer chains by following destination mappings until a non-veneer target is reached. It then scans all instructions in all functions and rewrites direct call targets that point at veneer symbols.

## Dependencies
The file depends on `VeneerElimination.h`, BOLT function metadata, and AArch64-specific instruction recognition in `MCPlusBuilder`.

## Integration Points
By marking veneers pseudo and redirecting calls, this pass changes what later optimization and emission treat as real code. It relies on earlier disassembly/annotation stages to identify possible veneers and on later passes to respect pseudo functions.

## Risks
The pass is only as accurate as veneer recognition. False positives could redirect legitimate calls; false negatives leave veneers in place. Veneer-to-veneer chain resolution assumes acyclic mappings. Only non-indirect call instructions are rewritten, so indirect references to veneers are not handled here.

## Test and Build Signals
Runtime signal is `BOLT-INFO: number of removed linker-inserted veneers: ...`; debug output can show veneer call-site counts. Tests should cover tail-call veneers, absolute long veneers, annotated veneers, veneer chains, ignored functions, non-AArch64 skip, disabled option skip, and direct caller target rewriting.
