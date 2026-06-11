# Research: sources/llvm-project/clang/test/Driver/mcmodel.c

Source group: `group-005812-93a5a337b132`
Grouped report: `Docs/researches/groups/group-005812-93a5a337b132_research.md`

## `sources/llvm-project/clang/test/Driver/mcmodel.c`
Purpose: cross-target `-mcmodel=` policy test covering accepted values, remappings, invalid values, and incompatibilities such as AArch64 large+PIC and LoongArch extreme+PLT. Important behaviors: AIX `medium` is overridden to `large`, LoongArch uses `normal/medium/extreme` rather than generic small/large names. Integration role: centralizes code-model option validation in the driver. Risk: many target-specific policy branches are encoded in exact diagnostics.
