# Research: sources/llvm-project/llvm/lib/Target/AArch64/CMakeLists.txt

Source group: `group-006423-c59d32b13067`
Grouped report: `Docs/researches/groups/group-006423-c59d32b13067_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/CMakeLists.txt`
- Top-level AArch64 target build manifest: declares the `AArch64` component group, runs TableGen for most generated target artifacts, builds `AArch64CodeGen`, and wires subdirectories for asm parser, disassembler, MC target desc, target info, and utils.
- `set(LLVM_TARGET_DEFINITIONS AArch64.td)` makes all following `tablegen(...)` commands derive from the AArch64 TableGen description; generated outputs cover asm matcher/writer, calling conv, DAG/GlobalISel, register/instr/subtarget info, disassembler tables, pseudo lowering, searchable tables, and exegesis.
- `add_llvm_target(AArch64CodeGen ...)` enumerates the concrete implementation units for SelectionDAG, GlobalISel, passes, scheduling, frame lowering, pointer auth, SME/SVE, stack tagging, etc.; `intrinsics_gen` is the explicit generation dependency.
- Link components show full backend integration: analysis/codegen core, `GlobalISel`, `SelectionDAG`, `AsmPrinter`, `Passes`, `TargetParser`, `TransformUtils`, vector/scalar transforms, plus AArch64 metadata libs.
- Risk/study note: this file is the dependency map for the whole target; if a new `.cpp` or generated `.inc` is missing here, the feature simply will not build or link.
