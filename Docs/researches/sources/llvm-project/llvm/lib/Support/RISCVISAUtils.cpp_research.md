# Research: sources/llvm-project/llvm/lib/Support/RISCVISAUtils.cpp

Source group: `group-006388-9b2de14c11fd`
Grouped report: `Docs/researches/groups/group-006388-9b2de14c11fd_research.md`

## `sources/llvm-project/llvm/lib/Support/RISCVISAUtils.cpp`
- Purpose: canonical ordering/comparison logic for RISC-V ISA extension names.
- Important symbols: `singleLetterExtensionRank`, `getExtensionRank`, `RISCVISAUtils::compareExtension`.
- Dependencies/integration: uses `RISCVISAUtils::AllStdExts` and simple string ranking; shared by TableGen and ISA info code.
- Risks/study notes: comparison intentionally ignores version numbers. The file documents incomplete category handling (`zxm` TODO), so canonicalization rules are not fully general yet.
