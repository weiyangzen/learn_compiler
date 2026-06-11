# Research: sources/llvm-project/llvm/include/llvm/ProfileData/MemProfRadixTree.h

Source group: `group-006228-571cefc6d48c`
Grouped report: `Docs/researches/groups/group-006228-571cefc6d48c_research.md`

## `sources/llvm-project/llvm/include/llvm/ProfileData/MemProfRadixTree.h`
- Purpose: declares helpers for converting memprof call-stack tables between map form and a compact radix-tree array representation.
- Important symbols: converters `FrameIdConverter`, `CallStackIdConverter`, `LinearFrameIdConverter`, `LinearCallStackIdConverter`; `CallerCalleePairExtractor`; `IndexedCallstackIdConverter`; `FrameStat`; `computeFrameHistogram`; `CallStackRadixTreeBuilder<FrameIdTy>`.
- Dependencies/config: uses `IndexedMemProfData`, `MemProf.h`, `BitVector`, endian helpers, and templating to work over hashed or linear frame IDs.
- Integration role: space optimization for indexed memprof serialization; readers decode linearized call-stack arrays back to inline `Frame` vectors, and callers can extract caller/callee relations from the compact structure.
- Risks: encoding uses negative `LinearFrameId` values as parent jumps, so signedness assumptions are subtle; traversal correctness depends on exact offset math and leaf-to-root ordering conventions.
- Study notes: the long comment describing the radix-array format is the key spec; study `LinearCallStackIdConverter` and `CallerCalleePairExtractor` to understand on-disk traversal.
