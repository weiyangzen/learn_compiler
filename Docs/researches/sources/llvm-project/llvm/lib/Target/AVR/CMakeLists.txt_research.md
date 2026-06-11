# Research: sources/llvm-project/llvm/lib/Target/AVR/CMakeLists.txt

Source group: `group-006493-ba4538748aa0`
Grouped report: `Docs/researches/groups/group-006493-ba4538748aa0_research.md`

## `sources/llvm-project/llvm/lib/Target/AVR/CMakeLists.txt`
Purpose: top-level AVR backend build definition and TableGen orchestration.
Important symbols/configuration: generates matcher/writer/calling-conv/DAG-isel/disassembler/instr/register/subtarget tables from `AVR.td`; defines `AVRCodeGen`; adds `AsmParser`, `Disassembler`, `MCTargetDesc`, `TargetInfo`.
Dependencies: `intrinsics_gen`, core LLVM codegen/MC/analysis libs.
Integration role: the build graph for the entire AVR backend.
Risks: TableGen outputs are foundational; ordering and library membership must stay consistent with source includes and registrations.
Study notes: this file is the backend inventory.
