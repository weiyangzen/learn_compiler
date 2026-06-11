# Research: sources/llvm-project/clang/test/Modules/module-file-modified.c

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/module-file-modified.c`
Purpose/role: verifies Clang rejects a PCM when its input header changed after build. Important symbols/configuration: build module `A` from `a.h`, overwrite `a.h`, then include it and expect fatal modified-since-built diagnostics plus rebuild note. Dependencies/integration: simple `module A { header "a.h" }` map. Risks/study notes: guards input validation on load, not just during import/build.
