# Research: sources/llvm-project/llvm/lib/Target/Lanai/Disassembler/CMakeLists.txt

Source group: `group-006518-b7bbf3b33fd2`
Grouped report: `Docs/researches/groups/group-006518-b7bbf3b33fd2_research.md`

## `sources/llvm-project/llvm/lib/Target/Lanai/Disassembler/CMakeLists.txt`
- Purpose: builds `LLVMLanaiDisassembler`.
- Important config: links `CodeGenTypes`, `LanaiDesc`, `LanaiInfo`, `MC`, `MCDisassembler`, `Support`.
- Dependencies/integration: consumes generated disassembler tables from top-level TableGen.
- Risks/study notes: thin build wrapper only.
