# Research: sources/llvm-project/clang/test/CodeGen/arm64-microsoft-status-reg.cpp

Source group: `group-005750-b4535251e69e`
Grouped report: `Docs/researches/groups/group-005750-b4535251e69e_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm64-microsoft-status-reg.cpp`
Purpose: tests `_ReadStatusReg` and `_WriteStatusReg` using Windows-style `ARM64_SYSREG` encodings. Important symbols are the macro family (`ARM64_CNTVCT`, `ARM64_PMCCNTR_EL0`, `ARM64_TPIDR_EL0`, etc.) and `check_ReadWriteStatusReg`; checks cover both textual assembly mnemonics and `llvm.read_register`/`llvm.write_register` metadata strings like `"3:3:14:0:2"`. Dependencies are MS ARM64 intrinsic declarations and AArch64 system-register naming. Integration role: validates constant decoding from Windows headers into backend-readable register references. Risk/study note: both pretty asm names and metadata encodings must stay synchronized with the same integer encoding logic.
