# Research: sources/llvm-project/clang/test/Modules/home-is-cwd-search-paths.c

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/home-is-cwd-search-paths.c`
Purpose/role: demonstrates a fragile visibility effect from `-fmodule-map-file-home-is-cwd` plus `-fmodules-embed-all-files`. Important symbols/configuration: modules `a` and `b`, `search.h`, pragma diagnostic records, embedded file path `search/search.h`; second build expects `'search.h' file not found` yet may see it via eager deserialization side effects. Dependencies/integration: `a.pcm` is force-loaded while building `b.pcm`. Risks/study notes: documents coupling between ASTReader pragma-diagnostic loading and header search; easy area for accidental behavior changes.
