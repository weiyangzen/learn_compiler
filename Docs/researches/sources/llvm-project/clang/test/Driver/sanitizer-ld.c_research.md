# Research: sources/llvm-project/clang/test/Driver/sanitizer-ld.c

Source group: `group-005819-7170f58a472f`
Grouped report: `Docs/researches/groups/group-005819-7170f58a472f_research.md`

## `sources/llvm-project/clang/test/Driver/sanitizer-ld.c`
Purpose: large driver/linker matrix for sanitizer runtime selection, library ordering, and platform-specific linker arguments across Linux, FreeBSD, Android, Darwin, Windows, PS4/PS5, and multiple sanitizers. Important configurations include `-shared-libsan`, `-static-libsan`, `-fno-sanitize-link-runtime`, CFI prereqs, minimal runtimes, coverage, relocatable links, and platform runtimes like `libclang_rt.*`, `--dynamic-list`, `--export-dynamic`, or console stub libraries; dependencies are `%clang`, `%clangxx`, fake `resource_dir`/sysroots, and `FileCheck`. Integration role: this file is the main ABI/runtime-linkage regression net for sanitizer driver logic; risk is brittleness from library naming/order changes and the huge matrix making failures noisy but valuable for toolchain stability.
