# Research: sources/llvm-project/clang/test/Analysis/Checkers/WebKit/local-vars-checked-const-member.cpp

Source group: `group-005034-1e2ff6045271`
Grouped report: `Docs/researches/groups/group-005034-1e2ff6045271_research.md`

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/local-vars-checked-const-member.cpp`
Purpose: `alpha.webkit.UncheckedLocalVarsChecker` test for locals derived from const vs mutable checked members and `unique_ptr` members.  
Key symbols/deps: `CheckedPtr`, `CheckedRef`, `ensureObj3/4/5`, `auto* obj = m_obj.get()`; study note is that the checker treats const guardian members as safe sources but warns on mutable members or helper paths that may expose unstable aliases.
