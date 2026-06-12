# Research: sources/llvm-project/bolt/include/bolt/Rewrite/MetadataRewriter.h

## Purpose

`MetadataRewriter.h` defines the abstract interface for BOLT metadata handlers. Metadata covers binary data that may reference code or data, such as debug info, unwind info, exception tables, notes, and embedded kernel metadata.

## Important APIs and Data Structures

- `MetadataRewriter` stores a human-readable `Name` and protected `BinaryContext &BC`.
- `getName()` identifies the rewriter.
- Virtual lifecycle hooks are `sectionInitializer()`, `preCFGInitializer()`, `postCFGInitializer()`, `preEmitFinalizer()`, and `postEmitFinalizer()`.
- All hooks default to `Error::success()`, letting subclasses override only relevant stages.

## Control Flow

Concrete rewriters are constructed with a name and binary context. `MetadataManager` calls hook methods at rewrite pipeline boundaries. A rewriter can inspect sections before functions are found, annotate functions before CFG construction, refine metadata after CFG construction, prepare changes before emission, and patch final contents after code addresses are known.

## Dependencies

The header depends on `BinaryContext`, LLVM `Error`, `StringRef`, and the surrounding BOLT core section/function model.

## Integration Points

Concrete metadata rewriters plug into `RewriteInstance` through `MetadataManager` and factory functions in `MetadataRewriters.h`. They use `BinaryContext` to resolve sections, functions, symbols, relocations, and final addresses.

## Risks

Subclasses must only assume state available at their current hook stage. A no-op default hook can hide missing overrides if a rewriter is registered but not fully implemented. Rewriter names are used for diagnostics, so vague names reduce debuggability.

## Test and Build Signals

Build signals include successful subclassing and manager dispatch. Behavioral signals include correct hook ordering, successful propagation of `Error` failures, and metadata-specific validation such as preserved unwind behavior, valid notes, or updated references after rewritten code is emitted.
