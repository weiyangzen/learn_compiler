# Research: sources/llvm-project/compiler-rt/lib/msan/msan_origin.h

## Purpose
Defines MSan's compact 32-bit origin ID encoding and helpers for heap, stack, and chained uninitialized-value origins.

## Important APIs/Data Structures
`class Origin` wraps a raw 32-bit ID. It provides classification (`isHeapOrigin`, `isStackOrigin`, `isChainedOrigin`), field extraction, heap stack-trace lookup, chained-origin walking, and factory functions `CreateStackOrigin`, `CreateHeapOrigin`, `CreateChainedOrigin`, and `FromRawId`. Constants define bit partitions for heap bit, chain depth bits, and ID masks.

## Control Flow
Heap origins store a StackDepot ID directly. Stack origins encode an index into stack-origin descriptor arrays. Chained origins store a bounded chain depth plus a ChainedOriginDepot ID that maps to `(current stack, previous origin)`. Creation of chained origins respects `origin_history_size`, per-stack use limits, StackDepot insertion success, and chained depot deduplication.

## Dependencies
Depends on sanitizer StackDepot and MSan chained-origin depot. It also reads `flags()` values, so include context must provide MSan flag declarations.

## Integration Points
Allocator and poisoning code create heap and chained origins. `msan.cpp` creates stack alloca origins. `msan_report.cpp` decodes origins for diagnostics. The bit encoding must match origin storage in shadow-origin memory.

## Risks
Only a limited number of bits are available for depth and IDs; masks and shifts must remain consistent. Origin IDs `0` and `-1` are invalid. Store-history limits can truncate histories, which is intentional but affects diagnostics.

## Test/Build Signals
Origin-tracking tests validate heap/stack/store reports and descendant queries. `origin_history_size` bounds are checked during flag initialization.
