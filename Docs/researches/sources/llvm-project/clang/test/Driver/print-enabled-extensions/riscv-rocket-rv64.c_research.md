# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/riscv-rocket-rv64.c

Source group: `group-005817-92a09475cf86`
Grouped report: `Docs/researches/groups/group-005817-92a09475cf86_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/riscv-rocket-rv64.c`
Purpose: very small frontend smoke test for `--print-enabled-extensions` on `rocket-rv64`. It only asserts the command works and emits `i`, `zicsr`, and `zifencei`, explicitly calling itself a “simple litmus test.” Integration role: minimum viable RISC-V printer coverage with low maintenance cost. Risk/study note: because it is sparse, it will not catch richer extension regressions.
