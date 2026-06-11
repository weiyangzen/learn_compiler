# Research: sources/llvm-project/llvm/lib/Target/BPF/MCTargetDesc/CMakeLists.txt

Source group: `group-006495-89171e2e578e`
Grouped report: `Docs/researches/groups/group-006495-89171e2e578e_research.md`

## `sources/llvm-project/llvm/lib/Target/BPF/MCTargetDesc/CMakeLists.txt`
Purpose: builds the BPF MC description library. Important configuration: sources are target-desc, asm backend, inst printer, code emitter, and ELF writer; links `MC`, `BPFInfo`, `Support`, and `TargetParser`. Integration role: separates MC description from higher-level codegen.
