# Research: sources/llvm-project/clang/test/CodeGen/noplt.c

Source group: `group-005772-78372921834f`
Grouped report: `Docs/researches/groups/group-005772-78372921834f_research.md`

## `sources/llvm-project/clang/test/CodeGen/noplt.c`
Purpose: verifies `-fno-plt` becomes the `nonlazybind` function attribute and emits related metadata (`RtLibUseGOT`).  
Important symbols/configuration: external `foo`, caller `bar`.  
Dependencies/integration: frontend option lowering into call-binding policy attributes/metadata.  
Risks/study notes: policy is linker/runtime-facing; failures affect relocation behavior rather than IR semantics.
