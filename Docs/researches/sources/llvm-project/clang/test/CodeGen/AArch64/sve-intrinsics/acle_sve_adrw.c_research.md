# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_adrw.c

Source group: `group-005123-5a57d913b326`
Grouped report: `Docs/researches/groups/group-005123-5a57d913b326_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_adrw.c`
Purpose: Confirms `svadrw_*` intrinsics lower to `@llvm.aarch64.sve.adrw.*`, covering word-scaled address generation.  
Important symbols/config: same four-way build matrix as related address tests; functions differ only by base/index type pairs and expected intrinsic vector widths (`nxv4i32`, `nxv2i64`).  
Dependencies/integration: exercises Clang CodeGen for AArch64 SVE ACLE wrappers and C++ mangling under both overloaded and non-overloaded APIs.  
Risks/study notes: no scalar, predicated, or immediate forms here; test value is consistency across sibling address intrinsics rather than algorithmic behavior.
