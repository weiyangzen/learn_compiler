# Research: sources/llvm-project/clang/test/Modules/modules-cache-path-canonicalization-output.c

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/modules-cache-path-canonicalization-output.c`
Purpose/role: checks identical module cache paths with different spellings produce byte-identical implicit PCM output. Important symbols/configuration: builds `M.pcm` under `%t/cache` and `%t/./cache` with `-fdisable-module-hash`, then `diff`s the PCM files. Dependencies/integration: simple `module M { header "M.h" }`. Risks/study notes: complements cache-key canonicalization by testing serialized output stability too.
