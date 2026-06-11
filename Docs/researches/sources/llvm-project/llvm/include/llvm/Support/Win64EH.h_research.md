# Research: sources/llvm-project/llvm/include/llvm/Support/Win64EH.h

Source group: `group-006237-26f7f8304494`
Grouped report: `Docs/researches/groups/group-006237-26f7f8304494_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/Win64EH.h`
Purpose: Win64/ARM/ARM64 exception-handling ABI constants and packed structures for unwind info. Important symbols are `UnwindOpcodes`, `UnwindCode`, flag constants (`UNW_ExceptionHandler`, etc.), `RuntimeFunction`, and `UnwindInfo` with helpers for version/flags/frame register and language-specific/chained-data access. Dependencies include endian-aware fixed-width types from `Endian.h`/`DataTypes.h`. Integration role: binary-layout contract for generating or reading Windows unwind tables in object emission and exception handling support. Risks/study notes: this file is highly ABI-sensitive; structure field sizes, little-endian wrappers, `NumCodes` padding `[(NumCodes+1)&~1]`, and mixed-architecture opcode space all matter for correctness.
