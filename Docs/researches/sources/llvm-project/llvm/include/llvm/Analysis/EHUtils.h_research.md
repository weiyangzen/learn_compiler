# Research: sources/llvm-project/llvm/include/llvm/Analysis/EHUtils.h

Source group: `group-006158-9c6244c84a84`
Grouped report: `Docs/researches/groups/group-006158-9c6244c84a84_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/EHUtils.h`
- Purpose: header-only utility to classify blocks reachable only through exception-handling paths.
- Important symbols: template `computeEHOnlyBlocks(FunctionT&, DenseSet<BlockT*>&)`.
- Dependencies: `DenseMap`, `DenseSet`, CFG predecessor/successor traversal, `isEHPad()`.
- Integration role: generic over function/block types; seeds start block as `NonEH`, EH pads as `EH`, and propagates status through a worklist.
- Risks/study notes: status lattice is simple (`Unknown < EH < NonEH`), so analysis is intentionally conservative. Only non-EH-pad successors are propagated through `AddSuccesors`, which is central to the “EH-only” definition here.
