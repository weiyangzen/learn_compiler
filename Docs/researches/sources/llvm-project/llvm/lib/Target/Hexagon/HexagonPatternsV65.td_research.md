# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonPatternsV65.td

Source group: `group-006514-b3246b3f08e9`
Grouped report: `Docs/researches/groups/group-006514-b3246b3f08e9_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonPatternsV65.td`

- Purpose: declares a small set of V65 gather/scatter-related pseudos used for HVX gather temporary-load resource modeling.
- Important symbols/config: multiclasses `vgathermh`, `vgathermw`, `vgathermhw`, `vgather_scatter_mh`, `vgathermhq`, `vgathermwq`, `vgathermhwq`, instantiated as `V6_vgatherm*_pseudo` and `V6_vgather_vscatter_mh_pseudo`.
- Dependencies: all defs inherit `CVI_GATHER_TMP_LD_Resource_NoOpcode`, use `IntRegs`, `ModRegs`, `HvxVR/HvxWR/HvxQR`, and encode `addrMode = BaseImmOffset` plus `accessSize = HalfWordAccess` or `WordAccess`.
- Integration role: these are not real encodings; they are codegen-only pseudos carrying operand shape and memory/resource metadata so later backend stages can reason about gather/scatter forms.
- Risks: every definition prints `.error "should not emit"`, so failure to expand/remove them is fatal. Because they claim both `mayLoad` and `mayStore`, downstream scheduling/resource logic must treat them carefully.
- Study notes: this file is narrowly scoped; the main thing to track is which register class each pseudo binds and what memory access size metadata it advertises.
