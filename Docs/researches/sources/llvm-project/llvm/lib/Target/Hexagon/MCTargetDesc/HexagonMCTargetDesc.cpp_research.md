# Research: sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonMCTargetDesc.cpp

Source group: `group-006518-b7bbf3b33fd2`
Grouped report: `Docs/researches/groups/group-006518-b7bbf3b33fd2_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonMCTargetDesc.cpp`
- Purpose: central Hexagon MC target registration and subtarget/streamer/instruction-analysis setup.
- Important symbols/config: CLI knobs like `-mno-compound`, `-mno-pairing`, deprecated `-mv*`, `-mhvx`, `-mno-hvx`, `-mhvx-ieee-fp`; `selectHexagonCPU`, `selectHexagonFS`, `completeHVXFeatures`, `GetELFFlags`, `HexagonMCInstrAnalysis`, and streamer classes for asm/ELF.
- Dependencies/integration: wires generated `HexagonGen*` descriptors into LLVM `TargetRegistry`; interacts with ELF flags, attribute emission, MC subtarget creation, and packet pretty-printing via `HexagonMCInstrInfo`.
- Risks/study notes: feature selection is spread across CPU string logic, CLI overrides, and post-creation feature-bit mutation; tiny-core compatibility via `ArchSubtarget` cache is subtle and guarded by a mutex; note the suspicious `"hexagon71t"` string in `createHexagonMCSubtargetInfo` alongside `"hexagonv67t"`.
