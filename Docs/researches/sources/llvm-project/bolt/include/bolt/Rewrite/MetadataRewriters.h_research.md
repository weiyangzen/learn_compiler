# Research: sources/llvm-project/bolt/include/bolt/Rewrite/MetadataRewriters.h

## Purpose

`MetadataRewriters.h` declares factory functions for concrete metadata rewriters available to BOLT. It keeps `RewriteInstance` from depending on concrete rewriter class definitions.

## Important APIs and Data Structures

- `createSDTRewriter(BinaryContext &)` creates a metadata rewriter for statically defined tracing metadata.
- `createGNUPropertyRewriter(BinaryContext &)` creates a metadata rewriter for GNU property metadata.
- The factories return `std::unique_ptr<MetadataRewriter>`.

## Control Flow

The rewrite driver calls these factories during metadata-manager initialization. Returned rewriters are registered with `MetadataManager`, which later invokes their lifecycle hooks at the appropriate pipeline stages.

## Dependencies

The header forward-declares `MetadataRewriter` and `BinaryContext` and depends only on standard `memory`.

## Integration Points

This file is a narrow registration surface between the core rewrite pipeline and concrete metadata rewriter implementations. It participates in the same stage model defined by `MetadataRewriter.h` and dispatched by `MetadataManager.h`.

## Risks

Factory declarations must match the implementation exactly or link failures will occur. Adding a new metadata rewriter requires both a factory and corresponding registration in the rewrite pipeline; declaring a factory alone does not make it run.

## Test and Build Signals

Build signals include successful linkage of both factories. Behavioral signals include SDT and GNU property rewriters being created, registered, and invoked during rewriting, with output metadata remaining valid after code movement.
