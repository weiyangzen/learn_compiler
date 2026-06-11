# Research: sources/llvm-project/llvm/include/llvm/MC/MCSFrame.h

Source group: `group-006221-b5227fef6892`
Grouped report: `Docs/researches/groups/group-006221-b5227fef6892_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/MCSFrame.h`
- Purpose and key symbols: declares `MCSFrameEmitter`, which emits SFrame unwind data from CFI-derived frame info and provides `encodeFuncOffset`.
- Integration, risks, study notes: sits alongside DWARF-frame machinery but targets a different unwind encoding format. The file is intentionally narrow; details live in implementation and in the `MCObjectStreamer` paths that trigger SFrame emission.
