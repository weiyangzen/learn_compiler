# Research: sources/llvm-project/llvm/lib/Target/DirectX/TargetInfo/CMakeLists.txt

Source group: `group-006500-519a0f17120d`
Grouped report: `Docs/researches/groups/group-006500-519a0f17120d_research.md`

## `sources/llvm-project/llvm/lib/Target/DirectX/TargetInfo/CMakeLists.txt`
Purpose: builds `LLVMDirectXInfo`, the target-info component. Important configuration: only source is `DirectXTargetInfo.cpp`; links `MC`, `Support`, `TargetParser`; depends on `DirectXCommonTableGen`. Integration role: minimal target registration library consumed by higher DirectX components. Risks/study notes: explicit tablegen dependency shows even the tiny target-info layer needs generated artifacts ready.
