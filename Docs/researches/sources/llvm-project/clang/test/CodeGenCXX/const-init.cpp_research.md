# Research: sources/llvm-project/clang/test/CodeGenCXX/const-init.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/const-init.cpp`
Baseline constant-init regression across language modes and the new constant interpreter: references to globals/functions, enums, reinterpret casts, label-address differences, compound literals, and bitfield truncation. Important symbols include `a/ar/fr/s`, `PR9558`, `PR11705`, `FoldableAddrLabelDiff`, `PR51105_a/b`, and `x`; the study note is that many cases intentionally must not fold, so the risk is over-eager frontend evaluation.
