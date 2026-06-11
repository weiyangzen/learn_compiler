# Research: sources/llvm-project/clang/test/Analysis/Scalable/ssaf-linker/Inputs/tu-1.json

Source group: `group-005035-233998162bcf`
Grouped report: `Docs/researches/groups/group-005035-233998162bcf_research.md`

## `sources/llvm-project/clang/test/Analysis/Scalable/ssaf-linker/Inputs/tu-1.json`
Valid TU summary input for the SSAF linker. It models six entities across `Analysis1` and `Analysis2`, with mixed `External`, `Internal`, and `None` linkage and cross-references that the linker must preserve or namespace-adjust. Study note: `shared_*` names are designed to collide across TUs to test linkage rules.
