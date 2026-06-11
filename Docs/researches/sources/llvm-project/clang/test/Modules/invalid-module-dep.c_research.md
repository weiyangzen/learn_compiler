# Research: sources/llvm-project/clang/test/Modules/invalid-module-dep.c

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/invalid-module-dep.c`
Purpose/role: checks diagnostics when a `-fmodule-file` dependency mapping does not match the dependency encoded inside another PCM. Important symbols/configuration: two variants `A-1.pcm` / `A-2.pcm`, module `B` built against `A-1.pcm`, then client loads `A-2.pcm` plus `B-1.pcm`; expects `-Wmodule-file-mapping-mismatch`, conflict notes, and “out of date and needs to be rebuilt”. Dependencies/integration: sysroot-style `A` and `B` module maps plus alternate build dir for `A`. Risks/study notes: good reference for prebuilt PCM dependency identity, not just module name matching.
