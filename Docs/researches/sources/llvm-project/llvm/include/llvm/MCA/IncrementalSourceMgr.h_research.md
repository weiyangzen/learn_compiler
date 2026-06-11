# Research: sources/llvm-project/llvm/include/llvm/MCA/IncrementalSourceMgr.h

Source group: `group-006223-605db496d27b`
Grouped report: `Docs/researches/groups/group-006223-605db496d27b_research.md`

## `sources/llvm-project/llvm/include/llvm/MCA/IncrementalSourceMgr.h`
Purpose: `SourceMgr` implementation for dynamically adding instructions rather than iterating a fixed sequence. Important symbols: `InstStorage` owner deque, `Staging` queue of ready `Instruction*`, `TotalCounter`, EOS flag, and optional `InstFreedCallback`. Dependencies: `SourceMgr.h`, `deque`, `Compiler.h`. Integration role: enables streaming or recycled-instruction workflows where producer and pipeline operate incrementally. Risks/study notes: `getInstructions()` is intentionally unusable; callers must rely on `peekNext/updateNext`, and recycled instruction lifetime must remain valid because `Staging` stores raw pointers.
