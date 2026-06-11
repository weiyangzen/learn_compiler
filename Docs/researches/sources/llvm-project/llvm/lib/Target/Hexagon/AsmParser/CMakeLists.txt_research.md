# Research: sources/llvm-project/llvm/lib/Target/Hexagon/AsmParser/CMakeLists.txt

Source group: `group-006500-519a0f17120d`
Grouped report: `Docs/researches/groups/group-006500-519a0f17120d_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/AsmParser/CMakeLists.txt`
Purpose: builds the unrelated `LLVMHexagonAsmParser` component. Important configuration: source `HexagonAsmParser.cpp`, links `MC`, `MCParser`, `Support`, `HexagonDesc`, `HexagonInfo`, and depends on `HexagonCommonTableGen`; also adds include dirs for sibling binary/source trees. Integration role: none to DirectX subset beyond showing neighboring target build conventions in the repo. Risks/study notes: because it is outside DirectX, it should not be used to infer DirectX parser architecture.
