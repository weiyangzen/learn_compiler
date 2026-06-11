# Research: sources/llvm-project/clang/test/VFS/external-names.c

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/VFS/external-names.c`
Purpose: end-to-end check of `use-external-names` effects on `__FILE__`, diagnostics, debug info, and dependency files. It includes `external-names.h` once or twice, and paired RUN lines compare true/false overlay settings. Risks/study: this file is the main behavioral spec for user-visible path naming under VFS.
