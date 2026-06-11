# Research: sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonAsmBackend.cpp

Source group: `group-006517-650586a56eff`
Grouped report: `Docs/researches/groups/group-006517-650586a56eff_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonAsmBackend.cpp`
Implements the Hexagon `MCAsmBackend`: object-writer creation, fixup-name parsing, fixup metadata, relocation forcing, fixup application, instruction relaxation via extenders, NOP emission with packet parse bits, and final layout padding/reshuffling. Important configuration and symbols are `mno-fixup`, `getFixupKindInfo`’s order-sensitive table, `shouldForceRelocation`, `adjustFixupValue`, `fixupNeedsRelaxationAdvanced`, `relaxInstruction`, `writeNopData`, and `finishLayout`; it depends on `HexagonFixupKinds`, `HexagonMCInstrInfo`, `HexagonMCChecker`, `HexagonMCShuffler`, and the ELF object writer. Risks/study notes: heavy use of magic bit masks, fatal `llvm_unreachable` paths on invalid fixups/ranges, mutable backend state for relaxation (`RelaxTarget`, `Extender`), and strict coupling to enum order in `HexagonFixupKinds.h`.
