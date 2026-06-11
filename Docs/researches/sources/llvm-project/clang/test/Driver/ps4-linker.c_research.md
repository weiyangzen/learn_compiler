# Research: sources/llvm-project/clang/test/Driver/ps4-linker.c

Source group: `group-005817-92a09475cf86`
Grouped report: `Docs/researches/groups/group-005817-92a09475cf86_research.md`

## `sources/llvm-project/clang/test/Driver/ps4-linker.c`
Purpose: tests PS4-specific linker flag forwarding and sysroot behavior. Important symbols are `-static`, `-lto-debug-options= -enable-jmc-instrument`, `--whole-archive -lSceDbgJmc`, `-crash-diagnostics-dir=...`, suppression of `-lto-debug-options` when unnecessary, and `--sysroot` sourcing from `SCE_ORBIS_SDK_DIR` or explicit override. Integration role: regression coverage for PS4 linker-driver specialization. Risk/study note: linker command-line text is brittle, especially around LTO/debug option formatting.
