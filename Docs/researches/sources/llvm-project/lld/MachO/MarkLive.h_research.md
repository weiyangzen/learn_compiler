# Research: sources/llvm-project/lld/MachO/MarkLive.h

## Purpose
`MarkLive.h` declares the Mach-O dead-strip marking entry point. It exposes liveness analysis to the writer/driver layer without exposing the traversal implementation.

## Important APIs/Data Structures
The only API is `void markLive()` in namespace `lld::macho`. There are no public data structures in this header.

## Control Flow
The header itself has no control flow. The contract is that callers invoke `markLive` after symbols, input sections, relocations, and config roots are available, and before layout/writing decides which sections to omit.

## Dependencies
There are no includes. The implementation depends on global Mach-O linker state, but the declaration intentionally avoids exposing those details.

## Integration Points
The driver or writer pipeline calls `markLive` when `-dead_strip` behavior is needed. Its result is encoded directly in `InputSection` and `Symbol` liveness flags used by layout, relocation, map-file output, and unwind processing.

## Risks
Because the API has no parameters, required preconditions are implicit. Calling too early, before relocations or all roots are known, can mark an incomplete graph. Calling too late, after layout has already filtered sections, would be ineffective.

## Test/Build Signals
Build coverage catches signature mismatches. Behavioral tests must be end-to-end dead-strip tests because the public API is global-state based. No build or tests were run for this research report.
