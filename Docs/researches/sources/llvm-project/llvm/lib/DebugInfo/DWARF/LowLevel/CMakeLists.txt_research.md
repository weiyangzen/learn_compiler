# Research: sources/llvm-project/llvm/lib/DebugInfo/DWARF/LowLevel/CMakeLists.txt

Source group: `group-006324-31d77be8fcff`
Grouped report: `Docs/researches/groups/group-006324-31d77be8fcff_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/DWARF/LowLevel/CMakeLists.txt`
- Purpose: defines the low-level DWARF component library `LLVMDebugInfoDWARFLowLevel`.
- Important configuration: sources are `DWARFCFIProgram.cpp`, `DWARFExpression.cpp`, and `DWARFUnwindTable.cpp`; headers come from `llvm/DebugInfo/DWARF/LowLevel`.
- Dependencies: intentionally minimal `LINK_COMPONENTS` set: `BinaryFormat`, `Support`, `TargetParser`.
- Integration role: this library is positioned below the higher-level `DebugInfo/DWARF` layer; the comment explicitly treats dependency minimization as a design constraint.
- Risks: adding parser or context-heavy dependencies here would violate the intended layering.
