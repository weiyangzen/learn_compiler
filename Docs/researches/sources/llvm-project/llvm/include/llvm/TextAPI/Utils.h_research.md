# Research: sources/llvm-project/llvm/include/llvm/TextAPI/Utils.h

Source group: `group-006243-71d4991b28f5`
Grouped report: `Docs/researches/groups/group-006243-71d4991b28f5_research.md`

## `sources/llvm-project/llvm/include/llvm/TextAPI/Utils.h`
Purpose: miscellaneous Darwin/TextAPI helpers for paths, symlinks, globs, alias lists, and platform-filtered search paths. Important symbols/configuration: `PATH_MAX` fallback, macros `MACCATALYST_PREFIX_PATH` and `DRIVERKIT_PREFIX_PATH`, `SymLink`, `replace_extension`, `shouldSkipSymLink`, `make_relative`, `isPrivateLibrary`, `createRegexFromGlob`, `AliasMap`, `parseAliasList`, `getPathsForPlatform`. Dependencies: filesystem/path/regex/memory-buffer support plus `Symbol.h`. Integration role: operational utility layer likely shared by TextAPI tools handling SDK layouts and symbol alias files. Risks/study notes: some helpers are pure path-string logic (`isPrivateLibrary`), others may touch the filesystem; alias parsing couples names with `EncodeKind`, so aliases are symbol-kind-sensitive.
