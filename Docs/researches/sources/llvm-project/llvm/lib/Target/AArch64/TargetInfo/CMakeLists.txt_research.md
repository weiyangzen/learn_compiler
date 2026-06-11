# Research: sources/llvm-project/llvm/lib/Target/AArch64/TargetInfo/CMakeLists.txt

Source group: `group-006429-e4d07297ba6c`
Grouped report: `Docs/researches/groups/group-006429-e4d07297ba6c_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/TargetInfo/CMakeLists.txt`
Purpose: builds the `LLVMAArch64Info` component from `AArch64TargetInfo.cpp`. Important configuration: links against `MC` and `Support`, adds the library to LLVM component `AArch64`, and declares a dependency on generated tablegen output `AArch64CommonTableGen`. Integration/risk/study notes: this is the build entry for target-info-only code, separate from codegen/MC implementation layers.
