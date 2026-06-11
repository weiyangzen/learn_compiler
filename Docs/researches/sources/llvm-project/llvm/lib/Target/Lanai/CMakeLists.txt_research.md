# Research: sources/llvm-project/llvm/lib/Target/Lanai/CMakeLists.txt

Source group: `group-006518-b7bbf3b33fd2`
Grouped report: `Docs/researches/groups/group-006518-b7bbf3b33fd2_research.md`

## `sources/llvm-project/llvm/lib/Target/Lanai/CMakeLists.txt`
- Purpose: top-level Lanai target build script and TableGen driver.
- Important config: declares `Lanai` component group; generates matcher/writer/calling-conv/DAG-isel/disassembler/instr/reg/subtarget artifacts; builds `LanaiCodeGen` and adds `AsmParser`, `Disassembler`, `MCTargetDesc`, `TargetInfo` subdirs.
- Dependencies/integration: `LanaiCommonTableGen` feeds multiple downstream libraries; `LanaiCodeGen` links parser/disassembler/info/desc plus standard codegen pieces.
- Risks/study notes: this file defines the generated-file surface area, so symbol/source mismatches often originate here.
