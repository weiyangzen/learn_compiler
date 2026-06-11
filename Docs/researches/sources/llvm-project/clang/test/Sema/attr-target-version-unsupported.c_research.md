# Research: sources/llvm-project/clang/test/Sema/attr-target-version-unsupported.c

Source group: `group-006050-66f91380c3d0`
Grouped report: `Docs/researches/groups/group-006050-66f91380c3d0_research.md`

## `sources/llvm-project/clang/test/Sema/attr-target-version-unsupported.c`
Purpose: checks that `target_version` is unknown on x86_64 and ignored with a warning. Single symbol `foo` isolates attribute recognition. Integration role: distinguishes AArch64-only `target_version` support from generic attribute parsing; study note: useful boundary test between front-end attribute tables and per-target enablement.
