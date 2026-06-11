# Research: sources/llvm-project/clang/test/Analysis/cxx-uninitialized-object-unionlike-constructs.cpp

Source group: `group-005039-206141115555`
Grouped report: `Docs/researches/groups/group-005039-206141115555_research.md`

## `sources/llvm-project/clang/test/Analysis/cxx-uninitialized-object-unionlike-constructs.cpp`
Regex-based suppression test for records with discriminator fields matching tag/kind names. It verifies both successful suppression via `IgnoreRecordsWithField="[Tt]ag|[Kk]ind"` and proper frontend rejection of an invalid regex.
