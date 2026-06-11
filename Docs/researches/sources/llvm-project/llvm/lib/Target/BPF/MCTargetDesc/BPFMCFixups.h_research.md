# Research: sources/llvm-project/llvm/lib/Target/BPF/MCTargetDesc/BPFMCFixups.h

Source group: `group-006495-89171e2e578e`
Grouped report: `Docs/researches/groups/group-006495-89171e2e578e_research.md`

## `sources/llvm-project/llvm/lib/Target/BPF/MCTargetDesc/BPFMCFixups.h`
Purpose: defines BPF-specific MC fixup kinds. Important symbol: `BPF::FK_BPF_PCRel_4` for long/32-bit PC-relative branches. Integration role: shared enum consumed by the code emitter and asm backend. Risk/study: the include guard name is a copy-paste mismatch (`SYSTEMZMCFIXUPS_H`), harmless if unique but a maintenance smell.
