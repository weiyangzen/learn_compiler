# Research: sources/llvm-project/llvm/lib/Target/ARM/CMakeLists.txt

Source group: `group-006487-7f976e9719ce`
Grouped report: `Docs/researches/groups/group-006487-7f976e9719ce_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/CMakeLists.txt`
Purpose: defines the ARM target build graph, TableGen outputs, main codegen library, and subdirectories for parser/disassembler/MC metadata.

Important configuration:
- `add_llvm_component_group(ARM HAS_JIT)` declares ARM as a component group with JIT support.
- `set(LLVM_TARGET_DEFINITIONS ARM.td)` makes `ARM.td` the source for all subsequent TableGen runs.
- TableGen emits the core generated artifacts for this target: asm matcher/writer, calling convention, DAG/global isel, disassembler tables, fast isel, MC emitter, pseudo lowering, register bank/info, subtarget info, searchable system register tables.
- `add_public_tablegen_target(ARMCommonTableGen)` exposes generated outputs for reuse by dependent subtargets/components.
- `add_llvm_target(ARMCodeGen ...)` builds the main backend, spanning instruction selection, frame lowering, register info, scheduling/optimization passes, MVE/Thumb support, hardening, and target machine integration.

Dependencies and integration role:
- `LINK_COMPONENTS` shows the backend’s breadth: `CodeGen`, `GlobalISel`, `SelectionDAG`, `AsmPrinter`, `MC`, `TargetParser`, analysis/transforms, and ARM-specific description/info/utils.
- `add_subdirectory(...)` partitions target functionality into `AsmParser`, `Disassembler`, `MCTargetDesc`, `TargetInfo`, and `Utils`, so this file is the structural hub for the ARM backend.

Risks and study notes:
- The TableGen list is ABI/tooling-relevant: generated disassembler tables and register/system-register data are consumed directly by runtime decode paths.
- This file is a strong map of backend scope: classic ARM/Thumb, VFP/NEON, MVE, GlobalISel, security hardening, and microarchitecture-specific passes are all visible here.
- Changes here can silently alter build products or registration ordering even without touching C++ sources.
