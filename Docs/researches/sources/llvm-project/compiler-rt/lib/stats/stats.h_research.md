# Research: sources/llvm-project/compiler-rt/lib/stats/stats.h

## Purpose
Defines the sanitizer statistics data format shared by the process runtime, clients, and compiler instrumentation.

## Important APIs/Data Structures
`kKindBits`, `StatInfo`, `StatModule`, and `CountFromData` are the important definitions.

## Control Flow
There is no runtime control flow except `CountFromData`, which masks off sanitizer-kind bits from a packed counter value.

## Dependencies
Depends on sanitizer internal integer types.

## Integration Points
Instrumentation emits modules and counters in this shape; `stats.cpp` serializes them and `stats_client.cpp` updates them.

## Risks
The `kKindBits` value must match LLVM transform code; changing structure layout breaks generated instrumentation and report readers.

## Test/Build Signals
Build signal is inclusion by both stats runtimes. Test signal is compatible packed counter decoding and module serialization.
