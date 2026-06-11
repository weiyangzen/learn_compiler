# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64ExpandImm.cpp

Source group: `group-006399-49380b6a6859`
Grouped report: `Docs/researches/groups/group-006399-49380b6a6859_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64ExpandImm.cpp`

Purpose: library code that expands immediate/address materialization pseudos into short AArch64 instruction sequences.

Important symbols/configuration:
- Public entrypoints: `AArch64_IMM::expandMOVImm` and `expandMOVAddr`.
- `ImmInsnModel` sequences are built by helpers such as `expandMOVImmSimple`, `tryToreplicateChunks`, `trySequenceOfOnes`, `tryCopyWithNegation`, `tryOrrOfLogicalImmediates`, `tryAndOfLogicalImmediates`, `tryEorOfLogicalImmediates`.
- Uses logical-immediate encoding via `AArch64_AM::processLogicalImmediate`.
- Address expansion for `MOVaddr*` emits `ADRP`, optional `MOVKXi` for tagged addresses, and `ADDXri`; Mach-O `MOVaddrBA` may instead use constant-pool `ADRP + LDRXui`.

Dependencies/integration:
- Pure expansion utility consumed by pseudo expansion code, not a pass itself.
- Depends on AArch64 opcode enums and address-mode helpers in `MCTargetDesc/AArch64AddressingModes.h`.

Risks:
- Heuristics choose among many equivalent-length encodings; subtle bugs here affect codegen correctness broadly.
- Several transforms rely on bit-pattern properties and rotation math; edge cases are handled with many specialized bailouts.
- Some comments note “FIXME” for missing additional two-instruction sequences.

Study notes:
- Strategy order matters: prefer `MOVZ/MOVN` aliases first, then single logical-immediate `ORR`, then 2-inst and 3-inst specialty patterns, then general `MOVK` chains.
- `expandMOVImmSimple` includes a 32-bit-high/low-half duplication shortcut that collapses longer sequences into a final `ORRXrs #32`.
