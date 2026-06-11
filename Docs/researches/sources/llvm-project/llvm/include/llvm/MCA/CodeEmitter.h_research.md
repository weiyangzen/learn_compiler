# Research: sources/llvm-project/llvm/include/llvm/MCA/CodeEmitter.h

Source group: `group-006222-952b5df162f2`
Grouped report: `Docs/researches/groups/group-006222-952b5df162f2_research.md`

## `sources/llvm-project/llvm/include/llvm/MCA/CodeEmitter.h`
`llvm-mca` utility that computes and caches instruction encodings for an `MCInst` sequence, returning them as `StringRef` slices into an internal `SmallString` buffer. Study point: encoding cache is keyed by instruction index (`MCID`) and stores `(base,length)` pairs, so callers rely on sequence stability.
