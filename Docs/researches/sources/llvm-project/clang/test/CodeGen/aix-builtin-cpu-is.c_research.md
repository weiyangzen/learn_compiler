# Research: sources/llvm-project/clang/test/CodeGen/aix-builtin-cpu-is.c

Source group: `group-005738-50db1d154e67`
Grouped report: `Docs/researches/groups/group-005738-50db1d154e67_research.md`

## `sources/llvm-project/clang/test/CodeGen/aix-builtin-cpu-is.c`
Purpose: verifies lowering of `__builtin_cpu_is` on AIX PowerPC for many processor-name spellings, including cases that constant-fold to `0` and cases that read `_system_configuration`. Important symbols/config: multiple `RUN`-generated single-file mains, `_system_configuration` field load at byte offset 4, and value checks for `power7/power8/...`; integration is AIX-specific builtin expansion and alias-name recognition. Risks/study notes: CPU-name tables and exact system-configuration offsets are ABI-sensitive and easy to regress when updating target metadata.
