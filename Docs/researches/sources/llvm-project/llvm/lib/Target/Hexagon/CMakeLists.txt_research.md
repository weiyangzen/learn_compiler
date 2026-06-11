# Research: sources/llvm-project/llvm/lib/Target/Hexagon/CMakeLists.txt

Source group: `group-006501-eb7b78b63dea`
Grouped report: `Docs/researches/groups/group-006501-eb7b78b63dea_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/CMakeLists.txt`
- Purpose: build definition for the Hexagon backend.
- Important symbols/configuration: `set(LLVM_TARGET_DEFINITIONS Hexagon.td)` drives all TableGen outputs. This file generates matcher/writer/calling-conv/DAG-isel/packetizer/disassembler/instr-info/emitter/register-info/SDNode/subtarget `.inc` files and exposes `HexagonCommonTableGen`.
- Dependencies: `HexagonCodeGen` is assembled from a large backend source list and links against LLVM analysis/codegen/core/MC/selection DAG support plus Hexagon-specific components (`HexagonAsmParser`, `HexagonDesc`, `HexagonInfo`).
- Integration role: top-level aggregation point for Hexagon codegen plus subdirectories `AsmParser`, `Disassembler`, `MCTargetDesc`, and `TargetInfo`.
- Risks: most Hexagon source files depend on generated headers from `Hexagon.td`, so feature or instruction-description edits fan out widely. Link-component coupling is explicit here; adding/removing backend functionality often requires touching this list.
- Study notes: use this as the source inventory and generated-file map. It also shows that `BitTracker.cpp` is part of `HexagonCodeGen`, even though the implementation itself is target-independent.
