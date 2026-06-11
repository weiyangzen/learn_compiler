# Research: sources/llvm-project/clang/test/Frontend/warning-poison-system-directories.c

Source group: `group-005824-9066a5b0410c`
Grouped report: `Docs/researches/groups/group-005824-9066a5b0410c_research.md`

## `sources/llvm-project/clang/test/Frontend/warning-poison-system-directories.c`
Purpose: validates `-Wpoison-system-directories` for unsafe host include paths during cross-compilation. Key configurations vary include-flag form, target presence, sysroot presence, and `-Werror`; integration is driver/header-search safety policy.
