# Research: sources/llvm-project/clang/test/Driver/split-debug.h

Source group: `group-005819-7170f58a472f`
Grouped report: `Docs/researches/groups/group-005819-7170f58a472f_research.md`

## `sources/llvm-project/clang/test/Driver/split-debug.h`
Purpose: special-case test that module builds not producing object files do not trigger split-DWARF postprocessing like `objcopy`. Integration role is preventing driver action leakage from ordinary object-producing flows into module-only compilation. Risk: small but catches accidental genericization of split-debug actions.
