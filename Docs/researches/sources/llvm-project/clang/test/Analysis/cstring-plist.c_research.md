# Research: sources/llvm-project/clang/test/Analysis/cstring-plist.c

Source group: `group-005038-4366cf538ddb`
Grouped report: `Docs/researches/groups/group-005038-4366cf538ddb_research.md`

## `sources/llvm-project/clang/test/Analysis/cstring-plist.c`
Plist serialization regression when `alpha.unix.cstring.OutOfBounds` is disabled. `strncpy` still executes on an undersized buffer, but the normalized plist must contain no diagnostics and no file entries, proving disabled-checker silence is serialized correctly.
