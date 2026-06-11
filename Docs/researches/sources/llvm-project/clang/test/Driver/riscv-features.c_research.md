# Research: sources/llvm-project/clang/test/Driver/riscv-features.c

Source group: `group-005818-abe4ab909814`
Grouped report: `Docs/researches/groups/group-005818-abe4ab909814_research.md`

## `sources/llvm-project/clang/test/Driver/riscv-features.c`
- Purpose: tests several driver-managed default/override feature knobs for RISC-V targets.
- Important configuration: default signed-char behavior, `+relax`, `+save-restore`, scalar/vector unaligned-memory features, unwind-table defaults on Linux, Android/Fuchsia default extension sets, and `i` vs `e` base ISA feature toggling.
- Dependencies: `FileCheck` on `-###` output; one `touch`ed object file to cover non-source invocation.
- Integration role: central regression file for default target-feature policy by platform and command-line override.
- Risks: combines many unrelated defaults, so failures may be hard to localize.
- Study note: Android/Fuchsia here intentionally receive richer defaults than bare-metal.
