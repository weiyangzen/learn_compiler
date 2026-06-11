# Research: sources/llvm-project/clang/test/Driver/embed-bitcode.c

Source group: `group-005808-5c9bf688d676`
Grouped report: `Docs/researches/groups/group-005808-5c9bf688d676_research.md`

## `sources/llvm-project/clang/test/Driver/embed-bitcode.c`
Purpose: broad `-fembed-bitcode` pipeline test covering compile staging, save-temps, LTO interaction, marker mode, linker `-bitcode_bundle`, linker-version-dependent `bitcode_process_mode`, and iOS minimum-version restrictions. Role: main embed-bitcode driver contract. Risk: many phase-specific behaviors and Apple-platform gates.
