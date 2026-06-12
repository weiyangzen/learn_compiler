# Research: sources/llvm-project/flang/lib/Optimizer/Transforms/AddAliasTags.cpp

## Purpose

`AddAliasTags.cpp` implements the FIR `AddAliasTags` pass, which attaches LLVM TBAA metadata attributes to FIR load/store-like operations through `FirAliasTagOpInterface`. It uses FIR alias analysis to classify accessed storage before FIR-to-LLVM lowering adds final metadata.

## Important APIs and Data Structures

- Command-line controls include `dummy-arg-tbaa`, `globals-tbaa`, `direct-tbaa`, `local-alloc-tbaa`, and `local-alloc-tbaa-threshold`.
- `getTypeSizeAndAlignment()` converts FIR types to LLVM-compatible layout information.
- `IntervalTy` and `IntervalSetTy` model byte ranges for variables sharing physical storage.
- `PassState` owns dominance, symbol table, LLVM type converter, alias-analysis cache, `TBAAForrest`, dummy-scope names, descriptor-containing type cache, and declaration-to-storage maps.
- Key methods include `processFunctionScopes()`, `getDeclarationScope()`, `typeReferencesDescriptor()`, `attachLocalAllocTag()`, `collectPhysicalStorageAliasSets()`, and `computeStorageDesc()`.
- `AddAliasTagsPass::runOnAliasInterface()` chooses and attaches the actual TBAA tag.

## Control Flow

The pass obtains module data layout, constructs `PassState`, and walks operations implementing `FirAliasTagOpInterface`. For each memory access, it skips descriptor-containing accesses, queries alias analysis for the source, determines the relevant dummy scope, and selects a TBAA tree/tag based on whether the source is a dummy argument, global, descriptor data, direct data, local allocation, Cray pointer, target, or pointer. For globals with physical storage, it computes byte intervals to distinguish non-overlapping common/equivalence storage while poisoning intervals that overlap descriptors.

## Dependencies

The file depends on FIR alias analysis, TBAA forest support, FIR builders/dialect/interfaces, data-layout support, FIR utility helpers, MLIR DLTI and dominance, LLVM command-line/debug utilities, and the external `supportCrayPointers` option from alias analysis.

## Integration Points

`Pipelines.cpp` runs `createAddAliasTags()` in the codegen pipeline when optimizing for speed, alias analysis is enabled, and legacy alias tags are disabled. FIR-to-LLVM later consumes these FIR-side TBAA tags along with additional codegen metadata.

## Risks

Incorrect tags can cause invalid alias assumptions and miscompiles, so descriptor-containing types and poisoned physical-storage intervals are conservatively skipped. The pass requires a valid module data layout. Dummy-scope selection depends on dominance. Threshold behavior for local allocations is a triage knob and can change metadata coverage. Cray pointer handling intentionally collapses to broad alias sets.

## Test and Build Signals

Build signals include successful linkage with alias-analysis and TBAA support. Tests should cover dummy arguments, target/pointer attributes, globals, direct box data, local `fir.alloca`/`fir.allocmem`, Cray pointers, common/equivalence byte intervals, overlapping descriptor-containing storage, dummy scopes, data-layout-dependent sizes, hidden option toggles, and presence or absence of `tbaa` attributes on FIR alias-tag operations.
