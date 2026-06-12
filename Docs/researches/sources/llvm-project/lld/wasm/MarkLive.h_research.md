# Research: sources/llvm-project/lld/wasm/MarkLive.h

## Purpose
`MarkLive.h` declares the wasm section-garbage-collection entry point. It keeps the liveness implementation private while exposing a single phase function to the driver.

## Important APIs/Data Structures
The only API is `void markLive()`. It operates indirectly on global linker context, symbol table contents, object-file chunks/elements, and synthetic symbols defined elsewhere.

## Control Flow
The driver calls `markLive()` after mergeable sections have been split and lazy symbols have been demoted. The implementation checks the GC option, marks reachable roots, follows relocations, and leaves live bits for later writer phases.

## Dependencies
The header has no includes beyond include guards and namespace declarations. Implementation dependencies are intentionally hidden in `MarkLive.cpp`.

## Integration Points
This is the boundary between high-level driver sequencing and GC internals. Writer code does not call this header directly; it consumes liveness after the driver phase completes.

## Risks
The minimal API makes call ordering the main contract. Calling before synthetic symbols, optional symbols, wrapper rewrites, or merge-piece splitting are complete can produce wrong liveness.

## Test/Build Signals
Build signals confirm the driver can link against `markLive()`. Behavioral tests should validate GC roots and removed-section reporting across code, data, globals, tags, tables, synthetic functions, and retained segments.
