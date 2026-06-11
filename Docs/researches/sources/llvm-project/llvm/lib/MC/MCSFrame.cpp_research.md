# Research: sources/llvm-project/llvm/lib/MC/MCSFrame.cpp

Source group: `group-006362-126049380eab`
Grouped report: `Docs/researches/groups/group-006362-126049380eab_research.md`

## `sources/llvm-project/llvm/lib/MC/MCSFrame.cpp`
- Purpose: lowers `MCDwarfFrameInfo` into `.sframe` data; `SFrameFRE` models one row (CFA/FP/RA offsets plus `FREInfo`), `SFrameFDE` models one function descriptor plus its row list, and `SFrameEmitterImpl` precomputes counts/offsets before emission because header/FDE fields depend on final layout.
- Integration/risk/study notes: depends on `MCObjectStreamer`, `MCContext`, DWARF CFI parsing, and `BinaryFormat/SFrame`; only AArch64 and AMD64 ABIs are hardcoded here, only CFA/FP/RA state is tracked, unsafe `.cfi_escape`, non-default RA columns, unsupported CFA bases, or incomplete remember/restore state cause warnings and the whole function’s SFrame info to be dropped; `encodeFuncOffset` is the relax-time bridge that picks `Addr1/2/4` and then encodes FRE PC deltas with target endianness.
