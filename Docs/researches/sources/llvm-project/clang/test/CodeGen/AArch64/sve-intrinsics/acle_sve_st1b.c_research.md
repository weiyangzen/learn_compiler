# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_st1b.c

Source group: `group-005141-da53a4311948`
Grouped report: `Docs/researches/groups/group-005141-da53a4311948_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_st1b.c`
- Purpose: validates narrowing byte stores, where larger lane types are truncated to 8-bit elements before storage.
- Important symbols/configuration: same macro/SME setup as neighboring files; runs check both explicit and overloaded ACLE forms plus parse-only SVE/SME compilation.
- Codegen pattern under test: data vectors are explicitly `trunc`ated to `i8` lanes, then stored via `llvm.masked.store.*` or scatter-store byte intrinsics; `vnum` forms scale offsets by the number of output bytes per vector (`vscale << 3`, `<< 2`, `<< 1` for 16/32/64-bit inputs).
- Dependencies/integration: reuses the same predicate conversion and scatter intrinsic families as `st1.c`, but adds truncation semantics as the main behavior under test.
- Risks/study notes: important to distinguish source element width from stored element width; address scaling follows stored byte count, not original lane width, and the checks are designed to catch that.
