# Research: sources/llvm-project/bolt/include/bolt/Rewrite/MetadataManager.h

## Purpose

`MetadataManager.h` declares a stage-based dispatcher for BOLT metadata rewriters. It centralizes registration and execution of handlers that read, annotate, update, or finalize non-code metadata during binary rewriting.

## Important APIs and Data Structures

- `MetadataManager` owns `SmallVector<std::unique_ptr<MetadataRewriter>, 1> Rewriters`.
- `registerRewriter()` adds a new metadata handler.
- Stage methods are `runSectionInitializers()`, `runInitializersPreCFG()`, `runInitializersPostCFG()`, `runFinalizersPreEmit()`, and `runFinalizersAfterEmit()`.

## Control Flow

`RewriteInstance` creates and registers metadata rewriters, then calls the manager at each pipeline boundary. Each manager method iterates registered rewriters and invokes the corresponding virtual hook. The hook stages match BOLT's transition from section discovery, to pre-CFG disassembly, to post-CFG function state, to pre-emit finalization, to post-emit patching.

## Dependencies

The header depends on `MetadataRewriter`, `BinaryContext` forward declaration, `SmallVector`, and standard `unique_ptr`.

## Integration Points

The manager is embedded in `RewriteInstance` and coordinates concrete rewriters created through `MetadataRewriters.h`, such as SDT and GNU property handlers. It provides the common ordering model used by debug, unwind, note, and other metadata-like sections.

## Risks

Stage ordering is important: a rewriter that expects CFG state cannot run during section initialization, and a rewriter that needs original section data must run before emission mutates state. Errors from rewriters must be surfaced consistently by the implementation; silently continuing after metadata failure can produce broken output binaries.

## Test and Build Signals

Build signals include successful compilation of registered rewriters and manager implementation. Behavioral signals include each rewriter hook running at the correct pipeline stage, errors being reported, and metadata sections remaining consistent after code movement and final emission.
