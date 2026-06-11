# Research: sources/llvm-project/clang/test/Driver/darwin-sdk-with-prefix.c

Source group: `group-005808-5c9bf688d676`
Grouped report: `Docs/researches/groups/group-005808-5c9bf688d676_research.md`

## `sources/llvm-project/clang/test/Driver/darwin-sdk-with-prefix.c`
Purpose: shows SDK compatibility comes from `SDKSettings.json`, not directory basename. It checks that an iPhone SDK copied under a `MacOSX...sdk` name still drives iOS inference and warns only for incompatible explicit targets. Role: SDK identification behavior pin. Risk: directory-name heuristics must not override metadata.
