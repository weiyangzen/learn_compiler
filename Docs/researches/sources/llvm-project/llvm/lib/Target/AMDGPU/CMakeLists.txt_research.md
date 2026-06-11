# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/CMakeLists.txt

Source group: `group-006446-b4db90263300`
Grouped report: `Docs/researches/groups/group-006446-b4db90263300_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/CMakeLists.txt`
- Purpose: top-level build definition for the AMDGPU target backend and its TableGen outputs.
- It defines component group `AMDGPU`, then runs TableGen over `AMDGPU.td`, `AMDGPUGISel.td`, and `R600.td` to produce assembler matcher/writer, calling convention, DAG isel, disassembler tables, instruction info, code emitter, pseudo lowering, register bank/info, SDNode info, searchable tables, subtarget info, and GlobalISel combiner outputs.
- `add_public_tablegen_target(AMDGPUCommonTableGen)` exposes those generated files for downstream target pieces.
- `add_llvm_target(AMDGPUCodeGen ...)` builds the main backend library from a very large source list spanning:
  - AMDGPU/GCN codegen, scheduling, lowering, legalizer, GlobalISel, metadata, hazard handling, MIR formatting, memory utilities,
  - legacy `R600*` backend pieces,
  - SI-specific passes and instruction support.
- Link dependencies show the backend’s integration surface: AMDGPU desc/info/utils plus broad LLVM subsystems including `CodeGen`, `GlobalISel`, `MC`, `MIRParser`, `Passes`, `SelectionDAG`, `TargetParser`, and optimization/analysis libraries.
- Subdirectories `AsmParser`, `Disassembler`, `MCA`, `MCTargetDesc`, `TargetInfo`, and `Utils` split out ancillary AMDGPU target components.
- Integration role: this file is the build graph root for AMDGPU target codegen; any new `.td` output or backend source usually needs registration here.
- Risk/study note: the file couples build correctness to generated artifacts very tightly. Missing a `tablegen(...)` output or source registration causes opaque compile/link failures elsewhere.
