# Research: sources/llvm-project/llvm/lib/Target/AArch64/TargetInfo/AArch64TargetInfo.cpp

Source group: `group-006429-e4d07297ba6c`
Grouped report: `Docs/researches/groups/group-006429-e4d07297ba6c_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/TargetInfo/AArch64TargetInfo.cpp`
Purpose: defines singleton `Target` objects and the C ABI initializer `LLVMInitializeAArch64TargetInfo()` that registers AArch64 target names with `TargetRegistry`. Important symbols: `getTheAArch64leTarget`, `getTheAArch64beTarget`, `getTheAArch64_32Target`, `getTheARM64Target`, `getTheARM64_32Target`; registration covers canonical triples plus legacy `arm64`/`arm64_32` `-march` spellings. Integration/risk/study notes: this is pure target discovery/bootstrap code; the notable detail is that `arm64` names are registered without claiming `Triple::aarch64` matching, so triple ownership remains with the canonical AArch64 targets.
