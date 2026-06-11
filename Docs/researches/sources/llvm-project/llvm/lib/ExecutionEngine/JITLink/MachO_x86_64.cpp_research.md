# Research: sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/MachO_x86_64.cpp

Source group: `group-006333-b422aeded87a`
Grouped report: `Docs/researches/groups/group-006333-b422aeded87a_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/MachO_x86_64.cpp`
Implements Mach-O/x86-64 graph building, relocation normalization, GOT/stub construction, compact-unwind passes, and final link orchestration for x86-64. Key pieces are `MachOLinkGraphBuilder_x86_64`, `MachONormalizedRelocationType`, `getRelocKind`, `parsePairRelocation`, `addRelocations`, `buildGOTAndStubs_MachO_x86_64`, and `link_MachO_x86_64`; relocations become `x86_64::*` edge kinds, including GOT/TLV relaxation requests. Dependencies are parallel to the arm64 file but target `x86_64.h` and x86-64 compact-unwind traits. Risks/study notes: several relocations depend on exact implicit-addend formulas (`-4`, `-1/-2/-4` variants), anonymous PC-relative relocations resolve via section lookup plus synthesized target address, and unsupported relocation kinds fail early rather than degrading.
