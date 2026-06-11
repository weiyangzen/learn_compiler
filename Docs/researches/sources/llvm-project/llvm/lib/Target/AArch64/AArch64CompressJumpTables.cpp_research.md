# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64CompressJumpTables.cpp

Source group: `group-006399-49380b6a6859`
Grouped report: `Docs/researches/groups/group-006399-49380b6a6859_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64CompressJumpTables.cpp`

Purpose: post-RA machine pass that rewrites `JumpTableDest32` users to 8-bit or 16-bit entry forms when all target blocks fit within a smaller span.

Important symbols/configuration:
- `computeBlockSize` sums `TII->getInstSizeInBytes`, bailing on `INLINEASM`/`INLINEASM_BR`.
- `scanFunction` computes conservative upper-bound block offsets, including worst-case alignment padding.
- `compressJumpTable` chooses `JumpTableDest8`, `JumpTableDest16`, or keeps 32-bit form.
- `AArch64FunctionInfo::setJumpTableEntryInfo` records compressed entry size and minimum-block symbol.
- Stats: `NumJT8`, `NumJT16`, `NumJT32`.

Dependencies/integration:
- Needs `MachineJumpTableInfo` contents and `AArch64Subtarget`.
- Disabled when `force32BitJumpTables()` unless the function has `minsize`.
- New PM preserves CFG analyses when changed.

Risks:
- Offset computation is intentionally conservative; missed compression is possible when true layout is tighter.
- Inline asm blocks disable the optimization for the whole function because block sizes cannot be bounded safely.
- Span check uses `Span / 4`, assuming 4-byte alignment/unit scaling for table entries.

Study notes:
- Compression requires both a reachable ADR range to the minimum block (`isInt<21>(MinOffset - Offset)`) and a bounded span across all JT destinations.
- The pass walks instructions again after `scanFunction` because per-instruction offsets inside blocks matter for each jump-table use.
