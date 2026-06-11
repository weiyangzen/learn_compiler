# Research: sources/llvm-project/llvm/lib/CodeGen/GCEmptyBasicBlocks.cpp

Source group: `group-006277-51a990bc2a7b`
Grouped report: `Docs/researches/groups/group-006277-51a990bc2a7b_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/GCEmptyBasicBlocks.cpp`
- Purpose: removes machine basic blocks containing no “real” code and rewires predecessors/jump tables to the lexical fallthrough successor.
- Important symbols/config: `removeEmptyBlocks()` skips the final block, EH pads, and address-taken blocks; “real code” excludes position markers, `IMPLICIT_DEF`, `KILL`, and debug instructions; statistic `NumEmptyBlocksRemoved`.
- Dependencies: `MachineJumpTableInfo`, `ReplaceUsesOfBlockWith`, successor maintenance, legacy/new-PM machine pass wrappers.
- Integration role: CFG cleanup pass after earlier transformations leave empty blocks behind.
- Risks: only fallthrough-based removal is implemented, so the last block and sensitive blocks remain; removal rewrites jump tables but does not attempt more complex EH/address-taken cases.
- Study notes: the pass is intentionally conservative and purely structural.
