# Research: sources/llvm-project/llvm/lib/Target/Lanai/AsmParser/CMakeLists.txt

Source group: `group-006518-b7bbf3b33fd2`
Grouped report: `Docs/researches/groups/group-006518-b7bbf3b33fd2_research.md`

## `sources/llvm-project/llvm/lib/Target/Lanai/AsmParser/CMakeLists.txt`
- Purpose: builds `LLVMLanaiAsmParser`.
- Important config: includes parent source/binary dirs, links `CodeGenTypes`, `LanaiDesc`, `LanaiInfo`, `MC`, `MCParser`, `Support`, and depends on `LanaiCommonTableGen`.
- Dependencies/integration: parser depends on generated matcher output from the top-level Lanai TableGen target.
- Risks/study notes: missing/generated-header issues here usually trace back to `LanaiCommonTableGen` not running.
