# Research: sources/llvm-project/clang/test/Modules/header-search-paths-mismatch.c

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/header-search-paths-mismatch.c`
Purpose/role: regression test for module cache reuse when header search paths differ. Important symbols/configuration: `-fmodules`, `-fdisable-module-hash`, `-fmodules-skip-header-search-paths`, `-module-file-info`, `Mod`, `one/foo.h`, `two/foo.h`; it checks whether serialized “Header search paths” contain `one`. Dependencies/integration: synthetic `module.modulemap`, `mod.h`, and `tu.c` drive PCM creation / reuse behavior. Risks/study notes: mismatch detection only works if search paths are serialized; skipping them intentionally allows stale PCM reuse.
