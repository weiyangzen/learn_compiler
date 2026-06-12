# Research: sources/llvm-project/bolt/lib/Rewrite/MetadataManager.cpp

## Purpose

`MetadataManager.cpp` is the lifecycle dispatcher for BOLT metadata rewriters. It owns the ordered collection of `MetadataRewriter` instances and invokes each phase hook as the rewrite pipeline moves from section loading through CFG construction, emission, and post-emission cleanup.

## Important APIs and Data Structures

- `MetadataManager::registerRewriter()` appends a `std::unique_ptr<MetadataRewriter>` to the manager's `Rewriters` vector, preserving registration order.
- `runSectionInitializers()` calls `sectionInitializer()` after binary sections have been read.
- `runInitializersPreCFG()` calls `preCFGInitializer()` before CFG construction.
- `runInitializersPostCFG()` calls `postCFGInitializer()` after CFG construction.
- `runFinalizersPreEmit()` calls `preEmitFinalizer()` before binary context emission.
- `runFinalizersAfterEmit()` calls `postEmitFinalizer()` after emission.
- `MetadataRewriter::getName()` is used for debug and error messages.

## Control Flow

Each phase method iterates over every registered rewriter in insertion order. Before each call it emits an `LLVM_DEBUG` trace naming the rewriter and lifecycle point. If a rewriter returns an `Error`, the manager prints a `BOLT-ERROR` with phase context, converts the error to a string, and terminates with `exit(1)`.

There is no recovery, phase skipping, dependency sorting, or parallelism in this file. The manager assumes registration order is the intended ordering contract between rewriters.

## Dependencies

The file depends on `bolt/Rewrite/MetadataManager.h` for the manager and base rewriter declarations, and on LLVM support utilities for debug logging and `Error` formatting. It writes failures to `errs()` and debug traces to `dbgs()`.

## Integration Points

This manager is the common integration point for rewriters such as Linux kernel metadata, GNU property, pseudo probe, and restartable sequence support. Its phase names match the virtual hooks implemented by individual `MetadataRewriter` subclasses, so pipeline callers can trigger all metadata maintenance without knowing each rewriter's concrete type.

## Risks

Because errors call `exit(1)`, this manager is unsuitable for callers that need structured recovery after a metadata failure. Registration order is semantically important but not validated here, so a rewriter that depends on another phase result must be registered correctly elsewhere. A failing optional metadata rewriter can abort the whole rewrite, so rewriter implementations must distinguish absent metadata from malformed metadata.

## Test and Build Signals

Build signals include successful linkage against the metadata rewriter interface and LLVM `Error` utilities. Runtime signals include debug logs showing the expected phase order, fatal diagnostics that include the rewriter name and phase, and successful completion of all five lifecycle stages for binaries with multiple registered rewriters.
