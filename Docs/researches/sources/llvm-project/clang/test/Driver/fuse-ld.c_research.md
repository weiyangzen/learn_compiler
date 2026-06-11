# Research: sources/llvm-project/clang/test/Driver/fuse-ld.c

Source group: `group-005810-c31c1f5104f5`
Grouped report: `Docs/researches/groups/group-005810-c31c1f5104f5_research.md`

## `sources/llvm-project/clang/test/Driver/fuse-ld.c`
Purpose: main `-fuse-ld=` behavior test set. Important coverage includes deprecation warnings for absolute paths (`-Wfuse-ld-path`/`-Wextra`), valid/invalid linker-name selection on FreeBSD/Android/Windows/UEFI, and toolchain-based linker path derivation. Dependencies: tree fixtures for FreeBSD/Android/Windows and `FileCheck`. Study note: good reference for the distinction between linker “flavor” names (`bfd`, `gold`, `lld`) and deprecated explicit paths.
