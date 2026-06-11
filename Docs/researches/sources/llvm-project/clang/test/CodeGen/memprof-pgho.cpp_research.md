# Research: sources/llvm-project/clang/test/CodeGen/memprof-pgho.cpp

Source group: `group-005770-f56b703faac1`
Grouped report: `Docs/researches/groups/group-005770-f56b703faac1_research.md`

## `sources/llvm-project/clang/test/CodeGen/memprof-pgho.cpp`
Purpose: end-to-end test that MemProf-guided hot/cold allocation optimization composes with alloc-token instrumentation. Key symbols/config: split-file fixture, YAML profile, `-fmemory-profile-use`, `-mllvm -optimize-hot-cold-new`, `new char[10]`, alternate calls to `_Znam12__hot_cold_t` vs `__alloc_token__...`, and `!alloc_token`; integration role is pipeline interaction coverage between profile-guided heap optimization and sanitizer-like allocation tagging; risk/study note is the exact call target name and token metadata are the contract being frozen.
