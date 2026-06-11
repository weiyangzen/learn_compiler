# Research: sources/llvm-project/clang/test/Driver/baremetal-ld.c

Source group: `group-005806-0820ce15b869`
Grouped report: `Docs/researches/groups/group-005806-0820ce15b869_research.md`

## `sources/llvm-project/clang/test/Driver/baremetal-ld.c`
- Purpose: checks LTO plugin option forwarding for a generic bare-metal target.
- Key coverage: without LTO, no `-plugin-opt=mcpu`; with `-flto -O3`, linker gets `-plugin-opt=mcpu=cortex-m4` and `-plugin-opt=O3`.
- Dependencies/integration: `%clang -###`, `--target=armv7-unknown-none-eabi`, `-fuse-ld=ld`, `FileCheck`.
- Risks/study notes: narrow test, but important because plugin option omission changes LTO codegen defaults.
