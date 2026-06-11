# Research: sources/llvm-project/clang/test/CodeGen/cmse-clear-arg.c

Source group: `group-005763-cf200b8f8668`
Grouped report: `Docs/researches/groups/group-005763-cf200b8f8668_research.md`

## `sources/llvm-project/clang/test/CodeGen/cmse-clear-arg.c`
- Purpose: validates CMSE nonsecure-call argument scrubbing for aggregates with padding/bitfields under little-endian, big-endian, softfp, and hardfp modes.
- Important symbols/configuration: many structs/unions (`T0`, `T8`, `T15`, `T16`, `T18`, `T19`, `T20`) plus `__attribute__((cmse_nonsecure_call))` function pointers; comments document expected masks.
- Dependencies/integration: checks generated `and` masks and construction of aggregate register payloads (`insertvalue [N x i32/i64]`) before indirect calls, with ABI-specific call conventions for FP aggregates.
- Risks/study notes: ABI-heavy and endian-sensitive; this is about clearing non-addressable padding bits before crossing a security boundary.
