# Research: sources/llvm-project/clang/test/CodeGen/arm-asm-warn.c

Source group: `group-005738-50db1d154e67`
Grouped report: `Docs/researches/groups/group-005738-50db1d154e67_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-asm-warn.c`
Purpose: ensures ARM inline asm emits size-mismatch warnings for vector outputs while not warning on unrelated scalar cases. Important symbols/config: `t1` with ordinary asm, `t2` with `vldm` into Neon vectors, and expected warnings on `=r` constraints for vector values; integration is frontend asm constraint checking quality. Risks/study notes: warning selectivity matters; over-warning on legal scalar cases would be noisy.
