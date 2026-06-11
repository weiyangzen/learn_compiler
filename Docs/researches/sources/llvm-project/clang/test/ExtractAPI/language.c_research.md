# Research: sources/llvm-project/clang/test/ExtractAPI/language.c

Source group: `group-005821-fe87a50a23da`
Grouped report: `Docs/researches/groups/group-005821-fe87a50a23da_research.md`

## `sources/llvm-project/clang/test/ExtractAPI/language.c`
Cross-language serialization test for C, Objective-C, and Objective-C++ headers containing equivalent single globals. It verifies that only `interfaceLanguage` and symbol-kind namespaces change (`c.var`, `objective-c.var`, `objective-c++.var`) while metadata/module/platform remain structurally consistent; output is normalized and diffed separately per language mode. Study note: useful reference for language-tag propagation in SGF.
