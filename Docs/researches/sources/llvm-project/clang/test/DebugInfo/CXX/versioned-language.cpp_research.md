# Research: sources/llvm-project/clang/test/DebugInfo/CXX/versioned-language.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/versioned-language.cpp`
Verifies DWARF v6-style `sourceLanguageName`/`sourceLanguageVersion` emission for C++98 through C++2c, while DWARF5 omits those fields. This is compile-unit metadata policy coverage, useful for tracking language-version encoding changes independently of legacy `DW_LANG_*` behavior.
