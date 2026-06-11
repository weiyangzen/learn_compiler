# Research: sources/llvm-project/llvm/lib/Support/CRC.cpp

Source group: `group-006385-95b9accc4521`
Grouped report: `Docs/researches/groups/group-006385-95b9accc4521_research.md`

## `sources/llvm-project/llvm/lib/Support/CRC.cpp`
- Purpose: provides CRC-32 and JamCRC computation.
- Important symbols/config: when `LLVM_ENABLE_ZLIB` is off, uses a built-in 256-entry CRC table and Sarwate table-lookup algorithm; when on, delegates to `zlib`’s `crc32` in `UINT32_MAX`-sized slices. `JamCRC::update` flips init/xorout around `crc32`.
- Dependencies: `ArrayRef`, config macros, optional zlib.
- Integration role: checksum primitive used across support and tooling code without forcing zlib.
- Risks: zlib path depends on runtime zlib semantics and slices for >4 GiB inputs; fallback and zlib implementations must stay behaviorally identical.
- Study notes: JamCRC reuse is implemented by inverting standard CRC-32’s init/final XOR steps rather than duplicating the core loop.
