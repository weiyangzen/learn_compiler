# Research: sources/llvm-project/llvm/lib/Target/ARC/TargetInfo/CMakeLists.txt

Source group: `group-006470-3b2ee163aaee`
Grouped report: `Docs/researches/groups/group-006470-3b2ee163aaee_research.md`

## `sources/llvm-project/llvm/lib/Target/ARC/TargetInfo/CMakeLists.txt`
Build file for the `LLVMARCInfo` library. It only compiles `ARCTargetInfo.cpp` and links `MC` and `Support`.

Integration role:
- Separates target identity registration from the rest of the backend.
