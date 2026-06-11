# Research: sources/llvm-project/llvm/include/llvm/MC/MCSectionWasm.h

Source group: `group-006222-952b5df162f2`
Grouped report: `Docs/researches/groups/group-006222-952b5df162f2_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/MCSectionWasm.h`
Wasm section specialization tracks uniqueness, COMDAT/group symbol, object-section offset, data segment index, passive-segment state, metadata/data classification, and segment flags. It integrates Wasm data/code lowering and relocation addressing; risks are format-dependent interpretation of `SectionOffset`, plus `setPassive()`/`getPassive()` asserting data-section-only usage.
