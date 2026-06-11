# Research: sources/llvm-project/clang/test/Parser/cxx2c-variadic-friends.cpp

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/cxx2c-variadic-friends.cpp`
- Purpose: full parser/semantic stress test for variadic friend declarations and friend template interactions in C++2c.
- Key details: `Errors` covers illegal repetitions, pack expansions without packs, template friend rules, and misplaced `friend`; `VS` explores dependent packs, nested dependent names, shadowing, and unsupported dependent nested-name specifiers; `length_mismatch` checks instantiation-time pack-length diagnostics.
- Integration/risk/study notes: mixes parser acceptance with deep semantic validation. High-risk area is friend parsing in dependent contexts, especially pack expansions inside elaborated and nested template names.
