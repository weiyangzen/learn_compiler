# Research: sources/llvm-project/llvm/lib/Target/AArch64/AsmParser/CMakeLists.txt

Source group: `group-006423-c59d32b13067`
Grouped report: `Docs/researches/groups/group-006423-c59d32b13067_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AsmParser/CMakeLists.txt`
- Builds `LLVMAArch64AsmParser` from `AArch64AsmParser.cpp`; this is the AArch64 assembly parsing library plugged into the `AArch64` LLVM component.
- Includes parent source/binary dirs, which is typical here because generated `*.inc` files and shared target headers live one level up.
- Link dependencies show its layer boundaries: target metadata/utilities (`AArch64Desc`, `AArch64Info`, `AArch64Utils`, `TargetParser`) plus MC/parser infrastructure (`MC`, `MCParser`, `CodeGenTypes`, `Support`).
- Risk/study note: changes to parser behavior often depend on generated target descriptions outside this file; this CMake only exposes the assembly-parser slice and its link-time contracts.
