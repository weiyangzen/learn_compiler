# Research: sources/llvm-project/clang/test/Driver/riscv-profiles.c

Source group: `group-005818-abe4ab909814`
Grouped report: `Docs/researches/groups/group-005818-abe4ab909814_research.md`

## `sources/llvm-project/clang/test/Driver/riscv-profiles.c`
- Purpose: validates RISC-V profile names in `-march=` and their expansion to feature sets.
- Important configuration: covers profiles like `rvi20u32`, `rva20u64`, `rva23s64`, `rvb23*`, experimental `rvm23u32`, addition of extra extensions after `_`, and invalid profile diagnostics.
- Dependencies: `FileCheck` on `-target-feature` output and parse errors.
- Integration role: specifies the driver-facing contract for profile-based ISA selection, which sits above raw extension strings.
- Risks: profiles evolve with spec revisions; this file will churn with standards updates.
- Study note: especially useful for understanding how profiles imply both user-level and supervisor/hypervisor features.
