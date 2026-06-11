# Research: sources/llvm-project/clang/test/CodeCompletion/included-files.cpp

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/CodeCompletion/included-files.cpp`
Large include-path completion suite covering quoted vs angled includes, `-isystem` vs `-I`, backslash handling under MS compatibility, Qt/framework heuristics for extensionless headers, and special casing of `include`/`Headers` directories. The file is effectively the spec for filesystem-based include completion filtering.
