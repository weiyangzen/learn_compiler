# Research: sources/llvm-project/lld/COFF/CallGraphSort.cpp

## Purpose

`CallGraphSort.cpp` computes a section ordering from COFF call-graph profile data using the Call-Chain Clustering heuristic. The goal is to improve code locality by placing heavily connected input sections near one another within the same output section.

## Important APIs and Data Structures

The public entry point is `coff::computeCallGraphProfileOrder(COFFLinkerContext &ctx)`, returning `DenseMap<const SectionChunk *, int>`. Internal structures include `Edge`, `Cluster`, `CallGraphSort`, `sections`, `clusters`, and union-find `leaders`. Constants bound density degradation and maximum cluster size.

## Control Flow

The constructor reads `ctx.config.callGraphProfile`, canonicalizes section replacements through `repl`, ignores edges across output sections, creates cluster nodes, accumulates incoming weights, and records each node's best predecessor. `run` sorts clusters by density, conditionally merges into best predecessors when edge strength, size, and density tests pass, then sorts remaining clusters by density and assigns increasing order values. Optional `printSymbolOrder` writes ordered COMDAT symbol names.

## Dependencies

It depends on `CallGraphSort.h`, `COFFLinkerContext.h`, input files, symbols, LLVM `DenseMap`, `MapVector`, stable sort, filesystem streams, and COFF section/symbol classes.

## Integration Points

The writer/layout pipeline uses the returned order map when `/call-graph-ordering-file` or equivalent profile data is present. `printSymbolOrder` integrates with diagnostics or profile-inspection workflows.

## Risks

Edges across different output sections must be ignored or layout constraints are violated. Incorrect replacement handling can order discarded/ICF-folded chunks. Density thresholds tune layout quality; changes can regress performance without functional failures. Symbol-order output scans section files and filters COMDAT symbols.

## Test and Build Signals

Build signal is successful inclusion in `lldCOFF`. Runtime signals include COFF call-graph-ordering tests, stable symbol-order files, and links whose section ordering changes predictably with profile input.
