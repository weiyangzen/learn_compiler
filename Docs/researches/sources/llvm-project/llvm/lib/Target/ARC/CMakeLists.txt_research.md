# Research: sources/llvm-project/llvm/lib/Target/ARC/CMakeLists.txt

Source group: `group-006470-3b2ee163aaee`
Grouped report: `Docs/researches/groups/group-006470-3b2ee163aaee_research.md`

## `sources/llvm-project/llvm/lib/Target/ARC/CMakeLists.txt`
Build configuration for the ARC backend. It generates all ARC tablegen artifacts, defines the `ARCCodeGen` target, and wires subdirectories for disassembler, MC target description, and target info.

Important configuration:
- TableGen outputs: asm writer, calling convention, DAG isel, disassembler tables, instr info, register info, SD-node info, subtarget info.
- `ARCCodeGen` source list matches the core backend pieces visible in this prompt.
- Links against `ARCDesc`, `ARCInfo`, `SelectionDAG`, `CodeGen`, `MC`, and others.

Study note:
- Good manifest for backend architecture: codegen core, MC desc, disassembler, target-info split.
